<template>
	<div
		class="reader-experience"
		@pointermove="handleReaderActivity"
		@pointerdown="handleReaderActivity"
		@touchstart.passive="handleReaderActivity"
	>
		<header class="reader-header">
			<div class="reader-heading">
				<span class="reader-eyebrow">RUANG BACA</span>
				<h1>{{ bookMetadata?.title || 'Pembaca Buku' }}</h1>
				<p v-if="bookMetadata?.writer" class="reader-author">{{ bookMetadata.writer }}</p>
			</div>
			<button class="btn btn-primary reader-finish" type="button" @click="SelesaiBaca">
				Selesai Baca
			</button>
		</header>

		<section id="pdf-container" class="reader-document" aria-label="Halaman buku">
			<div
				ref="readerStage"
				class="reader-stage"
				@scroll.passive="handleReaderActivity"
				@touchstart.passive="handleTouchStart"
				@touchmove.passive="handleTouchMove"
				@touchend="handleTouchEnd"
			>
				<p v-if="pdfError" class="reader-error" role="alert">{{ pdfError }}</p>
				<div v-else ref="readerPage" class="reader-page">
					<canvas ref="pdfCanvas" aria-label="Halaman PDF"></canvas>
					<div ref="textLayerHost" class="reader-text-layer"></div>
				</div>
			</div>

			<p v-if="copyFeedback" class="reader-copy-feedback" role="status" aria-live="polite">
				{{ copyFeedback }}
			</p>

			<nav
				aria-label="Kontrol halaman dokumen"
				:class="['reader-controls', { 'is-visible': controlsVisible }]"
				@pointerenter="handleReaderActivity"
				@focusin="showReaderControls"
			>
				<button
					class="reader-control-button"
					type="button"
					aria-label="Halaman sebelumnya"
					:disabled="currentPage <= 1"
					@click="prevPage"
				>
					<i class="bi bi-chevron-left" aria-hidden="true"></i>
				</button>
				<span class="reader-page-count" aria-live="polite">{{ currentPage }} / {{ totalPages }}</span>
				<button
					class="reader-control-button"
					type="button"
					aria-label="Halaman berikutnya"
					:disabled="currentPage >= totalPages"
					@click="nextPage"
				>
					<i class="bi bi-chevron-right" aria-hidden="true"></i>
				</button>
				<label class="reader-zoom-label" for="reader-zoom">Ukuran</label>
				<select id="reader-zoom" v-model.number="zoom" aria-label="Perbesaran halaman" @change="renderPage">
					<option value="0.5">50%</option>
					<option value="0.75">75%</option>
					<option value="1">Pas</option>
					<option value="1.25">125%</option>
					<option value="1.5">150%</option>
					<option value="2">200%</option>
				</select>
			</nav>

			<loading
				:active="isLoading"
				:can-cancel="false"
				:is-full-page="true"
				:duration="0"
				:overlay="true"
				:spinner="true"
				color="#8080ff"
				background-color="#111111"
				:width="110"
				:height="110"
				:opacity="0.4"
				:z-index="1999"
				text="Memuat buku..."
			/>
		</section>

		<footer class="reader-note">
			<p>Konten ini tidak untuk dicetak.</p>
		</footer>
	</div>
</template>

<script setup>
import { ref, watch, onMounted, onUnmounted } from 'vue'
import { useRoute } from 'vue-router'
import * as pdfjsLib from 'pdfjs-dist'
import { TextLayerBuilder } from 'pdfjs-dist/web/pdf_viewer.mjs'
import Loading from 'vue-loading-overlay'
import 'vue-loading-overlay/dist/css/index.css'
import Swal from 'sweetalert2'

pdfjsLib.GlobalWorkerOptions.workerSrc = new URL('pdfjs-dist/build/pdf.worker.mjs', import.meta.url).toString()

const route = useRoute()
const pdfUrl = ref(null)
const pdfCanvas = ref(null)
const readerStage = ref(null)
const readerPage = ref(null)
const textLayerHost = ref(null)
const currentPage = ref(1)
const totalPages = ref(1)
const zoom = ref(1)
const isLoading = ref(false)
const pdfError = ref('')
const bookMetadata = ref(null)
const metadataLoading = ref(false)
const copyFeedback = ref('')
const controlsVisible = ref(true)
const book_id = ref(route.query.pdfToken || null)
const datenow = ref('')

let pdfDocument = null
let textLayerBuilder = null
let canvasRenderTask = null
let renderSequence = 0
let inactivityTimeout = null
let controlsTimeout = null
let copyFeedbackTimeout = null
let readInterval = null
let resizeTimeout = null
let touchStartX = 0
let touchEndX = 0

const getCsrfToken = () => {
	const token = document.querySelector('meta[name="csrf-token"]')?.getAttribute('content')
	if (!token) {
		throw new Error('Token CSRF tidak ditemukan.')
	}
	return token
}

const getCurrentDateTime = () => {
	const currentDateTime = new Date()
	const year = currentDateTime.getFullYear()
	const month = String(currentDateTime.getMonth() + 1).padStart(2, '0')
	const day = String(currentDateTime.getDate()).padStart(2, '0')
	const hours = String(currentDateTime.getHours()).padStart(2, '0')
	const minutes = String(currentDateTime.getMinutes()).padStart(2, '0')
	const seconds = String(currentDateTime.getSeconds()).padStart(2, '0')

	datenow.value = `${year}-${month}-${day} ${hours}:${minutes}:${seconds}`
}

const SendLastRead = async (active) => {
	try {
		await window.axios.post('/LastRead', {
			start: datenow.value,
			token: book_id.value,
			active,
		})
	} catch (error) {
		console.error('Gagal memperbarui riwayat baca:', error)
	}
}

const SendLastReadSync = (active) => {
	try {
		const csrfToken = getCsrfToken()
		const data = JSON.stringify({
			start: datenow.value,
			token: book_id.value,
			active,
			_token: csrfToken,
		})

		if (navigator.sendBeacon) {
			navigator.sendBeacon('/LastRead', new Blob([data], { type: 'application/json' }))
			return
		}

		const xhr = new XMLHttpRequest()
		xhr.open('POST', '/LastRead', false)
		xhr.setRequestHeader('Content-Type', 'application/json;charset=UTF-8')
		xhr.setRequestHeader('X-CSRF-TOKEN', csrfToken)
		xhr.send(data)
	} catch (error) {
		console.error('Gagal menyimpan riwayat baca:', error)
	}
}

const loadBookMetadata = async (id) => {
	metadataLoading.value = true
	bookMetadata.value = null
	try {
		const response = await window.axios.get('/reader-book-info', { params: { token: id } })
		if (book_id.value === id) bookMetadata.value = response.data
	} catch (error) {
		console.error('Gagal memuat informasi buku:', error)
	} finally {
		if (book_id.value === id) metadataLoading.value = false
	}
}

const loadDecryptedPdf = async (id) => {
	if (!id) {
		pdfError.value = 'Buku tidak ditemukan. Silakan kembali ke koleksi dan buka buku lagi.'
		return
	}

	isLoading.value = true
	pdfError.value = ''
	try {
		const response = await window.axios.get('/book-pdf', {
			responseType: 'blob',
			params: { token: id },
		})
		if (book_id.value !== id) return

		const fileURL = URL.createObjectURL(new Blob([response.data], { type: 'application/pdf' }))
		const loadedDocument = await pdfjsLib.getDocument(fileURL).promise
		if (book_id.value !== id) {
			URL.revokeObjectURL(fileURL)
			await loadedDocument.destroy()
			return
		}

		if (canvasRenderTask) {
			canvasRenderTask.cancel()
			canvasRenderTask = null
		}
		renderSequence += 1
		if (textLayerBuilder) {
			textLayerBuilder.cancel()
			textLayerBuilder = null
		}
		if (pdfDocument) await pdfDocument.destroy()
		if (pdfUrl.value) URL.revokeObjectURL(pdfUrl.value)
		pdfUrl.value = fileURL
		pdfDocument = loadedDocument
		totalPages.value = pdfDocument.numPages
		currentPage.value = 1
		await renderPage()
		SendLastRead('N')
	} catch (error) {
		console.error('Gagal memuat PDF:', error)
		if (book_id.value === id) pdfError.value = 'Buku tidak dapat dimuat. Silakan coba kembali.'
	} finally {
		if (book_id.value === id) isLoading.value = false
	}
}

const renderPage = async () => {
	if (!pdfDocument || !readerStage.value || !pdfCanvas.value || !readerPage.value || !textLayerHost.value) return

	const sequence = ++renderSequence
	if (canvasRenderTask) {
		canvasRenderTask.cancel()
		canvasRenderTask = null
	}

	try {
		const page = await pdfDocument.getPage(currentPage.value)
		if (sequence !== renderSequence) return

		const baseViewport = page.getViewport({ scale: 1 })
		const stageStyles = window.getComputedStyle(readerStage.value)
		const horizontalPadding = parseFloat(stageStyles.paddingLeft) + parseFloat(stageStyles.paddingRight)
		const verticalPadding = parseFloat(stageStyles.paddingTop) + parseFloat(stageStyles.paddingBottom)
		const availableWidth = Math.max(100, readerStage.value.clientWidth - horizontalPadding - 16)
		const availableHeight = Math.max(100, readerStage.value.clientHeight - verticalPadding - 16)
		const fitScale = Math.min(availableWidth / baseViewport.width, availableHeight / baseViewport.height)
		const viewport = page.getViewport({ scale: fitScale * Number(zoom.value) })
		const canvas = pdfCanvas.value
		const context = canvas.getContext('2d')
		const outputScale = Math.min(window.devicePixelRatio || 1, 2)

		readerPage.value.style.width = `${Math.ceil(viewport.width)}px`
		readerPage.value.style.height = `${Math.ceil(viewport.height)}px`
		canvas.width = Math.ceil(viewport.width * outputScale)
		canvas.height = Math.ceil(viewport.height * outputScale)
		canvas.style.width = `${Math.ceil(viewport.width)}px`
		canvas.style.height = `${Math.ceil(viewport.height)}px`
		context.setTransform(outputScale, 0, 0, outputScale, 0, 0)

		const renderTask = page.render({ canvasContext: context, viewport })
		canvasRenderTask = renderTask
		await renderTask.promise
		if (canvasRenderTask === renderTask) canvasRenderTask = null
		if (sequence !== renderSequence) return

		if (textLayerBuilder) textLayerBuilder.cancel()
		textLayerHost.value.replaceChildren()
		const currentTextLayerBuilder = new TextLayerBuilder({ pdfPage: page, enablePermissions: false })
		currentTextLayerBuilder.div.style.width = `${Math.ceil(viewport.width)}px`
		currentTextLayerBuilder.div.style.height = `${Math.ceil(viewport.height)}px`
		textLayerBuilder = currentTextLayerBuilder
		textLayerHost.value.appendChild(currentTextLayerBuilder.div)
		await currentTextLayerBuilder.render(viewport)
		if (sequence !== renderSequence) currentTextLayerBuilder.cancel()
	} catch (error) {
		if (error?.name !== 'RenderingCancelledException') {
			console.error('Gagal menampilkan halaman buku:', error)
			pdfError.value = 'Halaman buku tidak dapat ditampilkan.'
		}
	}
}

const loadReaderContent = (id) => {
	book_id.value = id || null
	currentPage.value = 1
	pdfError.value = ''
	if (!id) {
		isLoading.value = false
		metadataLoading.value = false
		pdfError.value = 'Buku tidak ditemukan. Silakan kembali ke koleksi dan buka buku lagi.'
		return
	}
	if (canvasRenderTask) {
		canvasRenderTask.cancel()
		canvasRenderTask = null
	}
	renderSequence += 1
	if (textLayerBuilder) {
		textLayerBuilder.cancel()
		textLayerBuilder = null
	}
	loadBookMetadata(id)
	loadDecryptedPdf(id)
}

watch(
	() => route.query.pdfToken,
	(newId) => loadReaderContent(newId),
	{ immediate: true },
)

const prevPage = () => {
	if (currentPage.value > 1) {
		currentPage.value -= 1
		renderPage()
	}
}

const nextPage = () => {
	if (currentPage.value < totalPages.value) {
		currentPage.value += 1
		renderPage()
	}
}

const handleTouchStart = (event) => {
	touchStartX = event.changedTouches[0].clientX
	touchEndX = touchStartX
}

const handleTouchMove = (event) => {
	touchEndX = event.changedTouches[0].clientX
}

const handleTouchEnd = () => {
	const distance = touchEndX - touchStartX
	if (Math.abs(distance) < 60 || Number(zoom.value) > 1) return
	if (distance < 0) nextPage()
	else prevPage()
}

const setCopyFeedback = (message) => {
	copyFeedback.value = message
	clearTimeout(copyFeedbackTimeout)
	copyFeedbackTimeout = window.setTimeout(() => {
		copyFeedback.value = ''
	}, 3500)
}

const handleTextSelection = () => {
	const selection = window.getSelection()
	if (!selection || !selection.toString().trim() || !textLayerHost.value) return
	if (!textLayerHost.value.contains(selection.anchorNode) || !textLayerHost.value.contains(selection.focusNode)) return
	setCopyFeedback('Salinan dibatasi hingga 50 kata dan akan disertai sumber buku.')
}

const handleCopy = (event) => {
	const selection = window.getSelection()
	if (!selection || !selection.toString().trim() || !textLayerHost.value) return
	if (!textLayerHost.value.contains(selection.anchorNode) || !textLayerHost.value.contains(selection.focusNode)) return
	event.preventDefault()

	if (metadataLoading.value) {
		setCopyFeedback('Informasi buku sedang dimuat. Silakan salin kembali sebentar lagi.')
		return
	}
	if (!event.clipboardData) {
		setCopyFeedback('Browser tidak mengizinkan penyalinan teks ini.')
		return
	}

	const words = selection.toString().trim().split(/\s+/)
	const excerpt = words.slice(0, 50).join(' ')
	const metadata = bookMetadata.value || {}
	const details = [
		metadata.title ? `Judul: ${metadata.title}` : '',
		metadata.writer ? `Penulis: ${metadata.writer}` : '',
		metadata.isbn ? `ISBN: ${metadata.isbn}` : '',
		metadata.year ? `Tahun: ${metadata.year}` : '',
		`Sumber: ${window.location.origin}`,
	].filter(Boolean)

	event.clipboardData.setData('text/plain', `${excerpt}\n\n${details.join('\n')}`)
	setCopyFeedback(words.length > 50
		? 'Tersalin: maksimal 50 kata, beserta informasi sumber.'
		: 'Tersalin beserta informasi sumber.')
}

const preventSaveAndPrint = (event) => {
	if (event.ctrlKey && ['s', 'p'].includes(event.key.toLowerCase())) {
		event.preventDefault()
		event.stopPropagation()
		return
	}

	if (!['ArrowLeft', 'ArrowRight'].includes(event.key)) return
	const target = event.target
	if (target instanceof HTMLElement && (target.matches('button, select, input, textarea') || target.closest('.textLayer'))) return
	if (window.getSelection()?.toString()) return

	event.preventDefault()
	if (event.key === 'ArrowRight') nextPage()
	else prevPage()
}

const showReaderControls = () => {
	controlsVisible.value = true
	clearTimeout(controlsTimeout)
	controlsTimeout = window.setTimeout(() => {
		controlsVisible.value = false
	}, 2800)
}

const resetInactivityTimer = () => {
	clearTimeout(inactivityTimeout)
	inactivityTimeout = window.setTimeout(showInactivityPopup, 300000)
}

const handleReaderActivity = () => {
	showReaderControls()
	resetInactivityTimer()
}

const showInactivityPopup = async () => {
	const result = await Swal.fire({
		title: 'Masih membaca?',
		text: 'Sesi baca akan ditutup jika tidak ada aktivitas.',
		icon: 'warning',
		showCancelButton: true,
		confirmButtonText: 'Lanjut membaca',
		cancelButtonText: 'Selesai',
	})
	if (result.isConfirmed) resetInactivityTimer()
	else SelesaiBaca()
}

const SelesaiBaca = async () => {
	await SendLastRead('Y')
	window.location.href = '/'
}

const handleBeforeUnload = () => SendLastReadSync('Y')

const handleResize = () => {
	clearTimeout(resizeTimeout)
	resizeTimeout = window.setTimeout(renderPage, 120)
}

onMounted(() => {
	getCurrentDateTime()
	resetInactivityTimer()
	showReaderControls()
	readInterval = window.setInterval(() => SendLastRead('N'), 300000)
	document.addEventListener('selectionchange', handleTextSelection)
	document.addEventListener('copy', handleCopy)
	window.addEventListener('keydown', preventSaveAndPrint)
	window.addEventListener('resize', handleResize)
	window.addEventListener('beforeunload', handleBeforeUnload)
})

onUnmounted(() => {
	document.removeEventListener('selectionchange', handleTextSelection)
	document.removeEventListener('copy', handleCopy)
	window.removeEventListener('keydown', preventSaveAndPrint)
	window.removeEventListener('resize', handleResize)
	window.removeEventListener('beforeunload', handleBeforeUnload)
	clearTimeout(inactivityTimeout)
	clearTimeout(controlsTimeout)
	clearTimeout(copyFeedbackTimeout)
	clearTimeout(resizeTimeout)
	clearInterval(readInterval)
	if (canvasRenderTask) canvasRenderTask.cancel()
	if (textLayerBuilder) textLayerBuilder.cancel()
	if (pdfDocument) pdfDocument.destroy()
	if (pdfUrl.value) URL.revokeObjectURL(pdfUrl.value)
})
</script>

<style scoped>
.reader-experience {
	display: flex;
	width: 100%;
	height: 100vh;
	height: 100dvh;
	min-height: 100vh;
	flex-direction: column;
	overflow: hidden;
	color: #20332e;
	background: #f0f3f0;
}

.reader-header {
	z-index: 2;
	display: flex;
	min-height: 68px;
	flex: 0 0 auto;
	align-items: center;
	justify-content: space-between;
	gap: 1rem;
	padding: .65rem clamp(1rem, 4vw, 3rem);
	color: #fff;
	background: #145783;
	box-shadow: 0 2px 8px rgba(15, 50, 70, .12);
}

.reader-heading {
	min-width: 0;
}

.reader-heading h1 {
	display: -webkit-box;
	overflow: hidden;
	margin: .15rem 0 0;
	font-size: clamp(1.05rem, 2vw, 1.4rem);
	font-weight: 700;
	line-height: 1.2;
	text-overflow: ellipsis;
	-webkit-box-orient: vertical;
	-webkit-line-clamp: 1;
}

.reader-eyebrow {
	color: #b6e8e1;
	font-size: .65rem;
	font-weight: 800;
	letter-spacing: .12em;
}

.reader-author {
	overflow: hidden;
	margin: .2rem 0 0;
	color: #d7e8ef;
	font-size: .82rem;
	text-overflow: ellipsis;
	white-space: nowrap;
}

.reader-finish {
	flex: 0 0 auto;
	padding: .55rem 1rem;
	color: #fff;
	background: #145783;
	border-color: rgba(255, 255, 255, .7);
	border-radius: 7px;
	font-weight: 700;
}

.reader-finish:hover,
.reader-finish:focus-visible {
	color: #145783;
	background: #fff;
	border-color: #fff;
}

.reader-document {
	position: relative;
	display: flex;
	min-height: 0;
	flex: 1 1 auto;
	overflow: hidden;
	margin: 0;
	padding: 0;
	background: #e9eeea;
}

.reader-stage {
	display: flex;
	width: 100%;
	height: 100%;
	min-height: 0;
	box-sizing: border-box;
	align-items: center;
	justify-content: center;
	overflow: auto;
	padding: 1rem 1rem 4.5rem;
	overscroll-behavior: contain;
	scrollbar-color: #aab9b1 transparent;
	scrollbar-width: thin;
}

.reader-page {
	position: relative;
	flex: 0 0 auto;
	margin: auto;
	background: #fff;
	border: 1px solid #d5ddd7;
	box-shadow: 0 8px 28px rgba(30, 55, 43, .14);
}

.reader-page canvas {
	display: block;
	max-width: none;
}

.reader-text-layer {
	position: absolute;
	z-index: 1;
	inset: 0;
	user-select: text;
}

.reader-text-layer :deep(.textLayer) {
	position: absolute;
	inset: 0;
	overflow: hidden;
	line-height: 1;
	text-align: initial;
	text-size-adjust: none;
	transform-origin: 0 0;
	user-select: text;
}

.reader-text-layer :deep(.textLayer span),
.reader-text-layer :deep(.textLayer br) {
	position: absolute;
	color: transparent;
	cursor: text;
	transform-origin: 0 0;
	white-space: pre;
}

.reader-text-layer :deep(.textLayer span::selection) {
	color: transparent;
	background: rgba(35, 107, 88, .3);
}

.reader-error {
	max-width: 36rem;
	margin: auto;
	padding: 1.25rem 1.5rem;
	color: #7a2525;
	background: #fff;
	border: 1px solid #e8caca;
	border-radius: .75rem;
	text-align: center;
}

.reader-copy-feedback {
	position: absolute;
	z-index: 4;
	bottom: 4.5rem;
	left: 50%;
	max-width: calc(100% - 2rem);
	margin: 0;
	padding: .55rem .9rem;
	color: #fff;
	background: rgba(25, 50, 42, .94);
	border-radius: 999px;
	font-size: .82rem;
	text-align: center;
	transform: translateX(-50%);
}

.reader-controls {
	position: absolute;
	z-index: 3;
	bottom: .8rem;
	left: 50%;
	display: flex;
	max-width: calc(100% - 1rem);
	align-items: center;
	gap: .35rem;
	padding: .4rem;
	background: rgba(255, 255, 255, .97);
	border: 1px solid #d5ddd7;
	border-radius: 999px;
	box-shadow: 0 5px 20px rgba(20, 50, 40, .16);
	opacity: 0;
	pointer-events: none;
	transform: translate(-50%, .5rem);
	transition: opacity .2s ease, transform .2s ease, visibility .2s ease;
	visibility: hidden;
}

.reader-controls.is-visible,
.reader-controls:focus-within {
	opacity: 1;
	pointer-events: auto;
	transform: translate(-50%, 0);
	visibility: visible;
}

.reader-control-button {
	display: grid;
	width: 2.2rem;
	height: 2.2rem;
	flex: 0 0 auto;
	place-items: center;
	color: #145783;
	background: #f4f8fa;
	border: 1px solid #dce5e9;
	border-radius: 50%;
}

.reader-control-button:hover:not(:disabled) {
	color: #fff;
	background: #145783;
}

.reader-control-button:disabled {
	cursor: not-allowed;
	opacity: .45;
}

.reader-page-count {
	min-width: 3.2rem;
	color: #34495a;
	font-size: .82rem;
	font-variant-numeric: tabular-nums;
	text-align: center;
}

.reader-zoom-label {
	margin-left: .2rem;
	color: #55665f;
	font-size: .75rem;
}

.reader-controls select {
	max-width: 5.5rem;
	height: 2.2rem;
	padding: 0 .45rem;
	color: #34495a;
	background: #fff;
	border: 1px solid #dce5e9;
	border-radius: 999px;
	font-size: .8rem;
}

.reader-note {
	flex: 0 0 auto;
	padding: .25rem .75rem;
	color: #68756e;
	background: #f0f3f0;
	font-size: .7rem;
	text-align: center;
}

.reader-note p {
	margin: 0;
}

@media (max-width: 575px) {
	.reader-header {
		min-height: 60px;
		gap: .6rem;
		padding-inline: .85rem;
	}

	.reader-heading h1 {
		font-size: 1rem;
	}

	.reader-author {
		max-width: 52vw;
		font-size: .74rem;
	}

	.reader-finish {
		padding: .45rem .7rem;
		font-size: .82rem;
	}

	.reader-stage {
		padding: .6rem .5rem 4.1rem;
	}

	.reader-controls {
		bottom: .55rem;
		gap: .2rem;
		padding: .3rem;
	}

	.reader-control-button {
		width: 2rem;
		height: 2rem;
	}

	.reader-zoom-label {
		display: none;
	}

	.reader-controls select {
		height: 2rem;
	}

	.reader-copy-feedback {
		bottom: 4rem;
		border-radius: .65rem;
		font-size: .75rem;
	}
}

@media (prefers-reduced-motion: reduce) {
	.reader-controls {
		transition: none;
	}
}
</style>
