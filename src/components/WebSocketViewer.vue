<script setup lang="ts">
import { ref, onMounted, onUnmounted, computed } from 'vue'

interface WebSocketMessage {
  channel?: string
  event?: string
  data?: {
    message?: string
    sender?: string
    timestamp?: string
    [key: string]: unknown
  }
}

const messages = ref<WebSocketMessage[]>([])
const connectionStatus = ref<'connecting' | 'connected' | 'disconnected' | 'error'>('disconnected')
const ws = ref<WebSocket | null>(null)
const errorMessage = ref<string>('')
const connectionDetails = ref<string>('')
const closeCode = ref<number | null>(null)
const showConfig = ref(false)
const showNotificationPanel = ref(false)

// Notification API configuration
const notificationApiUrl = ref('https://websocket.dmpt.my.id/notification')
const notificationKey = ref('key')
const notificationSecret = ref('secret')
const sendingNotification = ref(false)
const notificationResult = ref<{ success: boolean; message: string } | null>(null)

// Test notification data
const testChannel = ref('test-channel-1')
const testEvent = ref('test-event')
const testMessage = ref('Test message 1')
const testSender = ref('test-user')

// Configuration options
const baseUrl = ref('websocket.dmpt.my.id/ws')
const useSecure = ref(true)
const wsPath = ref('')
const wsPort = ref('')
const autoConnect = ref(true)
const isTesting = ref(false)

// Channel subscription
const subscribedChannels = ref<string[]>([])
const autoSubscribe = ref(true)
const subscribeChannelInput = ref('test-channel-1')

// Sync subscribe channel with test channel
const syncSubscribeChannel = () => {
  if (testChannel.value && !subscribedChannels.value.includes(testChannel.value)) {
    subscribeChannelInput.value = testChannel.value
  }
}

// Common WebSocket paths to try
const commonPaths = ['', '/ws', '/socket', '/websocket', '/app', '/connection']

// Computed WebSocket URL
const wsUrl = computed(() => {
  const protocol = useSecure.value ? 'wss://' : 'ws://'
  const port = wsPort.value ? `:${wsPort.value}` : ''
  const path = wsPath.value
    ? wsPath.value.startsWith('/')
      ? wsPath.value
      : `/${wsPath.value}`
    : ''
  return `${protocol}${baseUrl.value}${port}${path}`
})

const connect = () => {
  try {
    // Disconnect existing connection if any
    if (ws.value) {
      ws.value.close()
      ws.value = null
    }

    connectionStatus.value = 'connecting'
    errorMessage.value = ''
    connectionDetails.value = ''
    closeCode.value = null

    const url = wsUrl.value
    console.log('Attempting to connect to:', url)

    ws.value = new WebSocket(url)

    ws.value.onopen = () => {
      connectionStatus.value = 'connected'
      errorMessage.value = ''
      connectionDetails.value = `Connected to ${url}`
      console.log('WebSocket connected:', url)

      // Auto-subscribe to channels if enabled
      if (
        autoSubscribe.value &&
        subscribedChannels.value.length === 0 &&
        subscribeChannelInput.value
      ) {
        subscribeToChannel(subscribeChannelInput.value)
      }
    }

    ws.value.onmessage = (event) => {
      console.log('Raw WebSocket message received:', event.data)
      try {
        const data = JSON.parse(event.data) as WebSocketMessage
        console.log('Parsed message:', data)
        messages.value.unshift({
          ...data,
          receivedAt: new Date().toISOString(),
        } as WebSocketMessage & { receivedAt: string })
      } catch (error) {
        console.log('Failed to parse as JSON, treating as plain text:', error)
        // If not JSON, display as plain text
        messages.value.unshift({
          data: {
            message: event.data,
            timestamp: new Date().toISOString(),
          },
          receivedAt: new Date().toISOString(),
        } as WebSocketMessage & { receivedAt: string })
      }
    }

    ws.value.onerror = (error) => {
      connectionStatus.value = 'error'
      const errorMsg = `Failed to connect to ${url}. Possible reasons:
- Server does not support WebSocket connections
- Incorrect URL or path
- SSL/TLS certificate issues (for wss://)
- Server is not running
- Firewall or network restrictions

Try:
- Using ws:// instead of wss:// (or vice versa)
- Adding a path like /ws or /socket
- Checking the server documentation for the correct endpoint`
      errorMessage.value = errorMsg
      connectionDetails.value = `Connection failed to ${url}`
      console.error('WebSocket error:', error, url)
    }

    ws.value.onclose = (event) => {
      closeCode.value = event.code
      connectionStatus.value = 'disconnected'

      let closeReason = ''
      switch (event.code) {
        case 1000:
          closeReason = 'Normal closure'
          break
        case 1001:
          closeReason = 'Going away'
          break
        case 1002:
          closeReason = 'Protocol error'
          break
        case 1003:
          closeReason = 'Unsupported data'
          break
        case 1006:
          closeReason = 'Abnormal closure (connection lost)'
          break
        case 1007:
          closeReason = 'Invalid frame payload data'
          break
        case 1008:
          closeReason = 'Policy violation'
          break
        case 1009:
          closeReason = 'Message too big'
          break
        case 1010:
          closeReason = 'Mandatory extension'
          break
        case 1011:
          closeReason = 'Internal server error'
          break
        case 1012:
          closeReason = 'Service restart'
          break
        case 1013:
          closeReason = 'Try again later'
          break
        case 1014:
          closeReason = 'Bad gateway'
          break
        case 1015:
          closeReason = 'TLS handshake'
          break
        default:
          closeReason = `Unknown code: ${event.code}`
      }

      connectionDetails.value = `Disconnected: ${closeReason} (Code: ${event.code})`
      if (event.reason) {
        connectionDetails.value += ` - ${event.reason}`
      }

      console.log('WebSocket disconnected:', event.code, event.reason)
      ws.value = null
    }
  } catch (error) {
    connectionStatus.value = 'error'
    errorMessage.value = `Failed to create connection: ${error instanceof Error ? error.message : 'Unknown error'}`
    connectionDetails.value = `Error: ${error instanceof Error ? error.message : 'Unknown error'}`
    console.error('Connection error:', error)
  }
}

const disconnect = () => {
  if (ws.value) {
    ws.value.close()
    ws.value = null
  }
}

const clearMessages = () => {
  messages.value = []
}

const getStatusColor = () => {
  switch (connectionStatus.value) {
    case 'connected':
      return '#4caf50'
    case 'connecting':
      return '#ff9800'
    case 'error':
      return '#f44336'
    default:
      return '#9e9e9e'
  }
}

const tryWsProtocol = () => {
  useSecure.value = false
  connect()
}

const tryWssProtocol = () => {
  useSecure.value = true
  connect()
}

const testCommonConfigurations = async () => {
  if (isTesting.value) return

  isTesting.value = true
  const originalPath = wsPath.value
  const originalSecure = useSecure.value
  const originalPort = wsPort.value

  const configurations = [
    { secure: false, path: '', port: '' },
    { secure: true, path: '', port: '' },
    { secure: false, path: '/ws', port: '' },
    { secure: true, path: '/ws', port: '' },
    { secure: false, path: '/socket', port: '' },
    { secure: true, path: '/socket', port: '' },
    { secure: false, path: '/websocket', port: '' },
    { secure: true, path: '/websocket', port: '' },
    { secure: false, path: '/app', port: '' },
    { secure: true, path: '/app', port: '' },
  ]

  for (const config of configurations) {
    if (!isTesting.value) break // Stop if manually disconnected

    useSecure.value = config.secure
    wsPath.value = config.path
    wsPort.value = config.port

    let connected = false

    await new Promise<void>((resolve) => {
      const timeout = setTimeout(() => {
        if (ws.value && !connected) {
          ws.value.close()
        }
        resolve()
      }, 2000) // Try each config for 2 seconds

      // Create temporary connection
      disconnect()
      connectionStatus.value = 'connecting'

      try {
        const url = wsUrl.value
        ws.value = new WebSocket(url)

        ws.value.onopen = () => {
          clearTimeout(timeout)
          connected = true
          isTesting.value = false
          connectionStatus.value = 'connected'
          connectionDetails.value = `Connected to ${url}`
          errorMessage.value = ''
          resolve()
        }

        ws.value.onerror = () => {
          // Error will be handled by onclose
        }

        ws.value.onclose = () => {
          if (!connected) {
            clearTimeout(timeout)
            resolve()
          }
        }

        ws.value.onmessage = (event) => {
          try {
            const data = JSON.parse(event.data) as WebSocketMessage
            messages.value.unshift({
              ...data,
              receivedAt: new Date().toISOString(),
            } as WebSocketMessage & { receivedAt: string })
          } catch {
            messages.value.unshift({
              data: {
                message: event.data,
                timestamp: new Date().toISOString(),
              },
              receivedAt: new Date().toISOString(),
            } as WebSocketMessage & { receivedAt: string })
          }
        }
      } catch {
        clearTimeout(timeout)
        resolve()
      }
    })

    // Small delay between attempts
    await new Promise((resolve) => setTimeout(resolve, 500))

    // If connected, stop testing
    if (connected && connectionStatus.value === 'connected') {
      break
    }
  }

  // Restore original if not connected
  if (connectionStatus.value !== 'connected') {
    useSecure.value = originalSecure
    wsPath.value = originalPath
    wsPort.value = originalPort
    connectionStatus.value = 'disconnected'
  }

  isTesting.value = false
}

onMounted(() => {
  if (autoConnect.value) {
    connect()
  }
})

const sendTestNotification = async () => {
  sendingNotification.value = true
  notificationResult.value = null

  // Sync and ensure subscribed to the test channel
  syncSubscribeChannel()
  if (testChannel.value && !subscribedChannels.value.includes(testChannel.value)) {
    if (ws.value && ws.value.readyState === WebSocket.OPEN) {
      subscribeToChannel(testChannel.value)
    }
  }

  try {
    const response = await fetch(notificationApiUrl.value, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        key: notificationKey.value,
        secret: notificationSecret.value,
      },
      body: JSON.stringify({
        channel: testChannel.value,
        event: testEvent.value,
        data: {
          message: testMessage.value,
          sender: testSender.value,
          timestamp: new Date().toISOString(),
        },
      }),
    })

    const responseText = await response.text()
    let responseData

    try {
      responseData = JSON.parse(responseText)
    } catch {
      responseData = responseText
    }

    if (response.ok) {
      notificationResult.value = {
        success: true,
        message: `Notification sent successfully! Response: ${JSON.stringify(responseData, null, 2)}`,
      }
    } else {
      notificationResult.value = {
        success: false,
        message: `Failed to send notification. Status: ${response.status}. Response: ${JSON.stringify(responseData, null, 2)}`,
      }
    }
  } catch (error) {
    notificationResult.value = {
      success: false,
      message: `Error sending notification: ${error instanceof Error ? error.message : 'Unknown error'}`,
    }
  } finally {
    sendingNotification.value = false
  }
}

const getCurlCommand = () => {
  return `curl -X POST ${notificationApiUrl.value} \\
     -H "Content-Type: application/json" \\
     -H "key: ${notificationKey.value}" \\
     -H "secret: ${notificationSecret.value}" \\
     -d '{
       "channel": "${testChannel.value}",
       "event": "${testEvent.value}",
       "data": {
         "message": "${testMessage.value}",
         "sender": "${testSender.value}",
         "timestamp": "$(date)"
       }
     }'`
}

const copyCurlCommand = async () => {
  try {
    await navigator.clipboard.writeText(getCurlCommand())
    notificationResult.value = {
      success: true,
      message: 'Curl command copied to clipboard!',
    }
    setTimeout(() => {
      notificationResult.value = null
    }, 2000)
  } catch (error) {
    notificationResult.value = {
      success: false,
      message: `Failed to copy: ${error instanceof Error ? error.message : 'Unknown error'}`,
    }
  }
}

const subscribeToChannel = (channel: string) => {
  if (!ws.value || ws.value.readyState !== WebSocket.OPEN) {
    console.warn('WebSocket is not connected. Cannot subscribe to channel:', channel)
    return
  }

  if (subscribedChannels.value.includes(channel)) {
    console.log('Already subscribed to channel:', channel)
    return
  }

  try {
    // Try different subscription message formats
    const subscribeMessages = [
      // Format 1: Simple subscribe
      JSON.stringify({ type: 'subscribe', channel }),
      // Format 2: Subscribe with action
      JSON.stringify({ action: 'subscribe', channel }),
      // Format 3: Subscribe event
      JSON.stringify({ event: 'subscribe', channel }),
      // Format 4: Join channel
      JSON.stringify({ type: 'join', channel }),
    ]

    // Try the first format (most common)
    const subscribeMessage = subscribeMessages[0]
    if (!subscribeMessage) {
      console.error('Failed to create subscribe message')
      return
    }
    console.log('Sending subscribe message:', subscribeMessage)
    ws.value.send(subscribeMessage)

    subscribedChannels.value.push(channel)
    console.log('Subscribed to channel:', channel)

    // Add a status message
    messages.value.unshift({
      data: {
        message: `Subscribed to channel: ${channel}`,
        timestamp: new Date().toISOString(),
      },
      receivedAt: new Date().toISOString(),
    } as WebSocketMessage & { receivedAt: string })
  } catch (error) {
    console.error('Error subscribing to channel:', error)
  }
}

const unsubscribeFromChannel = (channel: string) => {
  if (!ws.value || ws.value.readyState !== WebSocket.OPEN) {
    return
  }

  try {
    const unsubscribeMessages = [
      JSON.stringify({ type: 'unsubscribe', channel }),
      JSON.stringify({ action: 'unsubscribe', channel }),
      JSON.stringify({ event: 'unsubscribe', channel }),
      JSON.stringify({ type: 'leave', channel }),
    ]

    const unsubscribeMessage = unsubscribeMessages[0]
    if (!unsubscribeMessage) {
      console.error('Failed to create unsubscribe message')
      return
    }
    ws.value.send(unsubscribeMessage)
    subscribedChannels.value = subscribedChannels.value.filter((ch) => ch !== channel)
    console.log('Unsubscribed from channel:', channel)
  } catch (error) {
    console.error('Error unsubscribing from channel:', error)
  }
}

const sendSubscribeMessage = () => {
  if (subscribeChannelInput.value.trim()) {
    subscribeToChannel(subscribeChannelInput.value.trim())
  }
}

onUnmounted(() => {
  disconnect()
})
</script>

<template>
  <div class="websocket-viewer">
    <div class="header">
      <h1>WebSocket Viewer</h1>
      <div class="controls">
        <div class="status-indicator">
          <span class="status-dot" :style="{ backgroundColor: getStatusColor() }"></span>
          <span class="status-text">{{ connectionStatus }}</span>
        </div>
        <button
          v-if="connectionStatus === 'disconnected' || connectionStatus === 'error'"
          @click="connect"
          class="btn btn-primary"
        >
          Connect
        </button>
        <button v-else @click="disconnect" class="btn btn-secondary">Disconnect</button>
        <button @click="clearMessages" class="btn btn-secondary" :disabled="messages.length === 0">
          Clear Messages
        </button>
      </div>
    </div>

    <div class="config-section">
      <button @click="showConfig = !showConfig" class="btn btn-secondary">
        {{ showConfig ? 'Hide' : 'Show' }} Configuration
      </button>

      <div v-if="showConfig" class="config-panel">
        <div class="config-item">
          <label>Server URL:</label>
          <input v-model="baseUrl" type="text" class="input-field" />
        </div>
        <div class="config-item">
          <label>Port (optional):</label>
          <input v-model="wsPort" type="text" class="input-field" placeholder="e.g., 8080, 3000" />
        </div>
        <div class="config-item">
          <label>Path (optional):</label>
          <input v-model="wsPath" type="text" class="input-field" placeholder="/ws or /socket" />
          <div class="path-presets">
            <span class="preset-label">Quick paths:</span>
            <button
              v-for="path in commonPaths"
              :key="path"
              @click="wsPath = path"
              class="preset-btn"
              :class="{ active: wsPath === path }"
            >
              {{ path || '/' }}
            </button>
          </div>
        </div>
        <div class="config-item">
          <label>
            <input v-model="useSecure" type="checkbox" />
            Use Secure (wss://)
          </label>
        </div>
        <div class="config-item">
          <label>
            <input v-model="autoConnect" type="checkbox" />
            Auto-connect on mount
          </label>
        </div>
        <div class="config-item">
          <label>
            <input v-model="autoSubscribe" type="checkbox" />
            Auto-subscribe to channel on connect
          </label>
        </div>
        <div class="config-item">
          <label>Channel to subscribe:</label>
          <div style="display: flex; gap: 10px; align-items: center">
            <input
              v-model="subscribeChannelInput"
              type="text"
              class="input-field"
              placeholder="e.g., test-channel-1"
            />
            <button
              @click="sendSubscribeMessage"
              class="btn btn-primary"
              :disabled="connectionStatus !== 'connected'"
            >
              Subscribe
            </button>
          </div>
          <div v-if="subscribedChannels.length > 0" class="subscribed-channels">
            <span class="preset-label">Subscribed channels:</span>
            <span v-for="channel in subscribedChannels" :key="channel" class="channel-tag">
              {{ channel }}
              <button @click="unsubscribeFromChannel(channel)" class="channel-remove">×</button>
            </span>
          </div>
        </div>
        <div class="config-actions">
          <button @click="tryWsProtocol" class="btn btn-secondary" :disabled="isTesting">
            Try ws://
          </button>
          <button @click="tryWssProtocol" class="btn btn-secondary" :disabled="isTesting">
            Try wss://
          </button>
          <button @click="testCommonConfigurations" class="btn btn-primary" :disabled="isTesting">
            {{ isTesting ? 'Testing...' : 'Auto Test Common Configs' }}
          </button>
        </div>
      </div>
    </div>

    <div class="notification-section">
      <button @click="showNotificationPanel = !showNotificationPanel" class="btn btn-secondary">
        {{ showNotificationPanel ? 'Hide' : 'Show' }} Test Notification
      </button>

      <div v-if="showNotificationPanel" class="notification-panel">
        <h3>Send Test Notification</h3>
        <p class="notification-info">
          Send a test notification to the server. Make sure your WebSocket is connected to receive
          the message.
        </p>

        <div class="config-item">
          <label>Notification API URL:</label>
          <input v-model="notificationApiUrl" type="text" class="input-field" />
        </div>

        <div class="config-item">
          <label>Key:</label>
          <input v-model="notificationKey" type="text" class="input-field" />
        </div>

        <div class="config-item">
          <label>Secret:</label>
          <input v-model="notificationSecret" type="text" class="input-field" />
        </div>

        <div class="config-item">
          <label>Channel:</label>
          <input v-model="testChannel" type="text" class="input-field" />
          <small style="color: #666; font-size: 12px">
            Make sure this channel is subscribed in the WebSocket connection above
          </small>
        </div>

        <div class="config-item">
          <label>Event:</label>
          <input v-model="testEvent" type="text" class="input-field" />
        </div>

        <div class="config-item">
          <label>Message:</label>
          <input v-model="testMessage" type="text" class="input-field" />
        </div>

        <div class="config-item">
          <label>Sender:</label>
          <input v-model="testSender" type="text" class="input-field" />
        </div>

        <div class="config-actions">
          <button
            @click="sendTestNotification"
            class="btn btn-primary"
            :disabled="sendingNotification"
          >
            {{ sendingNotification ? 'Sending...' : 'Send Test Notification' }}
          </button>
        </div>

        <div v-if="notificationResult" class="notification-result">
          <div
            :class="{
              'result-success': notificationResult.success,
              'result-error': !notificationResult.success,
            }"
          >
            <pre>{{ notificationResult.message }}</pre>
          </div>
        </div>

        <div class="curl-command">
          <h4>Or use curl command:</h4>
          <pre class="curl-code">{{ getCurlCommand() }}</pre>
          <button @click="copyCurlCommand" class="btn btn-secondary btn-small">Copy Command</button>
        </div>
      </div>
    </div>

    <div v-if="errorMessage" class="error-message">
      <pre>{{ errorMessage }}</pre>
    </div>

    <div class="info">
      <p>
        <strong>WebSocket URL:</strong> <code>{{ wsUrl }}</code>
      </p>
      <p><strong>Status:</strong> {{ connectionStatus }}</p>
      <p v-if="connectionDetails"><strong>Details:</strong> {{ connectionDetails }}</p>
      <p v-if="closeCode !== null"><strong>Close Code:</strong> {{ closeCode }}</p>
      <p><strong>Messages received:</strong> {{ messages.length }}</p>
    </div>

    <div class="messages-container">
      <div v-if="messages.length === 0" class="empty-state">
        <p>No messages received yet. Waiting for data...</p>
      </div>
      <div v-for="(message, index) in messages" :key="index" class="message-card">
        <div class="message-header">
          <span v-if="message.channel" class="channel-badge">{{ message.channel }}</span>
          <span v-if="message.event" class="event-badge">{{ message.event }}</span>
          <span class="timestamp">
            {{
              message.data?.timestamp ||
              (message as WebSocketMessage & { receivedAt?: string }).receivedAt
            }}
          </span>
        </div>
        <div class="message-body">
          <pre>{{ JSON.stringify(message, null, 2) }}</pre>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.websocket-viewer {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  font-family:
    -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  padding-bottom: 20px;
  border-bottom: 2px solid #e0e0e0;
}

.header h1 {
  margin: 0;
  color: #2c3e50;
}

.controls {
  display: flex;
  gap: 15px;
  align-items: center;
}

.status-indicator {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 8px 16px;
  background-color: #f5f5f5;
  border-radius: 20px;
}

.status-dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  display: inline-block;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0%,
  100% {
    opacity: 1;
  }
  50% {
    opacity: 0.5;
  }
}

.status-text {
  text-transform: capitalize;
  font-weight: 500;
  font-size: 14px;
}

.btn {
  padding: 8px 16px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  font-weight: 500;
  transition: all 0.3s ease;
}

.btn-primary {
  background-color: #4caf50;
  color: white;
}

.btn-primary:hover {
  background-color: #45a049;
}

.btn-secondary {
  background-color: #2196f3;
  color: white;
}

.btn-secondary:hover {
  background-color: #0b7dda;
}

.btn:disabled {
  background-color: #cccccc;
  cursor: not-allowed;
}

.error-message {
  background-color: #ffebee;
  color: #c62828;
  padding: 12px;
  border-radius: 4px;
  margin-bottom: 20px;
  border-left: 4px solid #f44336;
}

.error-message pre {
  margin: 0;
  white-space: pre-wrap;
  word-wrap: break-word;
  font-family: inherit;
  font-size: 13px;
}

.config-section {
  margin-bottom: 20px;
}

.config-panel {
  background-color: #f9f9f9;
  padding: 15px;
  border-radius: 4px;
  margin-top: 10px;
  border: 1px solid #e0e0e0;
}

.config-item {
  margin-bottom: 15px;
}

.config-item label {
  display: block;
  margin-bottom: 5px;
  font-weight: 500;
  color: #333;
}

.input-field {
  width: 100%;
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
  box-sizing: border-box;
}

.input-field:focus {
  outline: none;
  border-color: #2196f3;
  box-shadow: 0 0 0 2px rgba(33, 150, 243, 0.2);
}

.config-item input[type='checkbox'] {
  margin-right: 8px;
}

.config-actions {
  display: flex;
  gap: 10px;
  margin-top: 15px;
  flex-wrap: wrap;
}

.path-presets {
  margin-top: 8px;
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

.preset-label {
  font-size: 12px;
  color: #666;
  font-weight: 500;
}

.preset-btn {
  padding: 4px 10px;
  font-size: 12px;
  border: 1px solid #ddd;
  background-color: white;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.2s ease;
}

.preset-btn:hover {
  background-color: #f0f0f0;
  border-color: #2196f3;
}

.preset-btn.active {
  background-color: #2196f3;
  color: white;
  border-color: #2196f3;
}

.info code {
  background-color: #f5f5f5;
  padding: 2px 6px;
  border-radius: 3px;
  font-family: 'Courier New', monospace;
  font-size: 13px;
  color: #d63384;
}

.notification-section {
  margin-bottom: 20px;
}

.notification-panel {
  background-color: #f9f9f9;
  padding: 20px;
  border-radius: 4px;
  margin-top: 10px;
  border: 1px solid #e0e0e0;
}

.notification-panel h3 {
  margin-top: 0;
  color: #2c3e50;
}

.notification-info {
  color: #666;
  font-size: 14px;
  margin-bottom: 20px;
}

.notification-result {
  margin-top: 15px;
  padding: 12px;
  border-radius: 4px;
}

.result-success {
  background-color: #e8f5e9;
  color: #2e7d32;
  border-left: 4px solid #4caf50;
}

.result-error {
  background-color: #ffebee;
  color: #c62828;
  border-left: 4px solid #f44336;
}

.notification-result pre {
  margin: 0;
  white-space: pre-wrap;
  word-wrap: break-word;
  font-family: 'Courier New', monospace;
  font-size: 12px;
}

.curl-command {
  margin-top: 20px;
  padding-top: 20px;
  border-top: 1px solid #e0e0e0;
}

.curl-command h4 {
  margin-top: 0;
  margin-bottom: 10px;
  color: #2c3e50;
  font-size: 14px;
}

.curl-code {
  background-color: #2c3e50;
  color: #f8f8f2;
  padding: 15px;
  border-radius: 4px;
  overflow-x: auto;
  font-family: 'Courier New', monospace;
  font-size: 12px;
  line-height: 1.6;
  margin-bottom: 10px;
}

.btn-small {
  padding: 6px 12px;
  font-size: 12px;
}

.info {
  background-color: #f5f5f5;
  padding: 15px;
  border-radius: 4px;
  margin-bottom: 20px;
}

.info p {
  margin: 5px 0;
  color: #666;
}

.messages-container {
  max-height: 600px;
  overflow-y: auto;
  border: 1px solid #e0e0e0;
  border-radius: 4px;
  background-color: #fafafa;
}

.empty-state {
  padding: 40px;
  text-align: center;
  color: #999;
}

.message-card {
  background-color: white;
  margin: 10px;
  padding: 15px;
  border-radius: 4px;
  border-left: 4px solid #2196f3;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  transition: transform 0.2s ease;
}

.message-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15);
}

.message-header {
  display: flex;
  gap: 10px;
  align-items: center;
  margin-bottom: 10px;
  flex-wrap: wrap;
}

.channel-badge {
  background-color: #9c27b0;
  color: white;
  padding: 4px 10px;
  border-radius: 12px;
  font-size: 12px;
  font-weight: 500;
}

.event-badge {
  background-color: #ff9800;
  color: white;
  padding: 4px 10px;
  border-radius: 12px;
  font-size: 12px;
  font-weight: 500;
}

.timestamp {
  color: #666;
  font-size: 12px;
  margin-left: auto;
}

.message-body {
  background-color: #f9f9f9;
  padding: 10px;
  border-radius: 4px;
  overflow-x: auto;
}

.message-body pre {
  margin: 0;
  font-family: 'Courier New', monospace;
  font-size: 13px;
  line-height: 1.5;
  color: #333;
}

/* Scrollbar styling */
.messages-container::-webkit-scrollbar {
  width: 8px;
}

.messages-container::-webkit-scrollbar-track {
  background: #f1f1f1;
}

.messages-container::-webkit-scrollbar-thumb {
  background: #888;
  border-radius: 4px;
}

.messages-container::-webkit-scrollbar-thumb:hover {
  background: #555;
}

.subscribed-channels {
  margin-top: 8px;
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

.channel-tag {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  background-color: #4caf50;
  color: white;
  padding: 4px 10px;
  border-radius: 12px;
  font-size: 12px;
  font-weight: 500;
}

.channel-remove {
  background: none;
  border: none;
  color: white;
  cursor: pointer;
  font-size: 16px;
  font-weight: bold;
  padding: 0;
  width: 16px;
  height: 16px;
  display: flex;
  align-items: center;
  justify-content: center;
  line-height: 1;
  border-radius: 50%;
  transition: background-color 0.2s;
}

.channel-remove:hover {
  background-color: rgba(255, 255, 255, 0.3);
}
</style>
