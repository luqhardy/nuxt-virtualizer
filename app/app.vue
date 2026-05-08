<template>
  <div class="container">
    <h1></h1>
    
    <div class="controls">
      <button @click="startListening" :class="{ active: isListening }">
        {{ isListening ? 'Listening to Mic...' : 'Start Microphone' }}
      </button>
      <button v-if="isListening" @click="stopListening" class="stop-btn">
        Stop
      </button>
    </div>

    <p v-if="errorMessage" class="error">{{ errorMessage }}</p>

    <pre class="ascii-display">{{ asciiArt }}</pre>
  </div>
</template>

<script setup>
import { ref, onBeforeUnmount } from 'vue'

const asciiArt = ref('Waiting for microphone access...\n')
const isListening = ref(false)
const errorMessage = ref('')

let audioContext = null
let analyser = null
let source = null
let animationId = null
let dataArray = null
let mediaStream = null // To hold the active mic stream

const chars = [' ', '.', ':', '-', '=', '+', '*', '#', '%', '@']

const startListening = async () => {
  try {
    errorMessage.value = ''
    
    // 1. Request Microphone Access
    // NOTE: To use the "Screen Share" trick for true system audio, replace the line below with:
    // mediaStream = await navigator.mediaDevices.getDisplayMedia({ video: true, audio: true })
    mediaStream = await navigator.mediaDevices.getUserMedia({ audio: true })

    // 2. Set up the Web Audio API
    audioContext = new (window.AudioContext || window.webkitAudioContext)()
    analyser = audioContext.createAnalyser()
    
    // Connect the live stream to the analyser
    source = audioContext.createMediaStreamSource(mediaStream)
    source.connect(analyser)
    
    // Note: We DO NOT connect the analyser to audioContext.destination here.
    // If we did, it would play the microphone input back through the speakers, causing a massive feedback loop!

    analyser.fftSize = 64
    const bufferLength = analyser.frequencyBinCount
    dataArray = new Uint8Array(bufferLength)

    isListening.value = true
    drawVisualizer()

  } catch (err) {
    console.error('Error accessing audio:', err)
    errorMessage.value = 'Could not access audio. Please ensure permissions are granted.'
  }
}

const drawVisualizer = () => {
  animationId = requestAnimationFrame(drawVisualizer)
  analyser.getByteFrequencyData(dataArray)

  let frameString = ''

  for (let i = 0; i < dataArray.length; i++) {
    const amplitude = dataArray[i]
    const barLength = Math.floor((amplitude / 255) * 40)
    const charIndex = Math.floor((amplitude / 255) * (chars.length - 1))
    const char = chars[charIndex] || ' '
    
    frameString += char.repeat(barLength) + '\n'
  }

  asciiArt.value = frameString || 'Waiting for audio data...'
}

const stopListening = () => {
  isListening.value = false
  cancelAnimationFrame(animationId)
  
  // Stop all audio tracks to turn off the microphone light on your computer
  if (mediaStream) {
    mediaStream.getTracks().forEach(track => track.stop())
  }
  if (audioContext) {
    audioContext.close()
    audioContext = null
  }
  
  asciiArt.value = 'Microphone disconnected.\n'
}

// Cleanup if the user navigates away
onBeforeUnmount(() => {
  stopListening()
})
</script>

<style scoped>
.container {
  display: flex;
  flex-direction: column;
  align-items: center;
  background-color: #ffffff;
  color: #ffffff;
  min-height: 100vh;
  font-family: sans-serif;
  padding: 2rem;
}

.controls {
  margin-bottom: 1rem;
  display: flex;
  gap: 1rem;
}

button {
  padding: 0.5rem 1rem;
  background: #238636;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-weight: bold;
}

button.active {
  background: #1f6feb;
}

button.stop-btn {
  background: #da3633;
}

.error {
  color: #ff7b72;
  margin-bottom: 1rem;
}

.ascii-display {
  background: #FFFFFF;
  color: #000000;
  padding: 2rem;
  font-family: 'Courier New', Courier, monospace;
  font-size: 14px;
  line-height: 1;
  letter-spacing: 2px;
  min-width: 300px;
  min-height: 400px;
}
</style>