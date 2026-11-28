

================================================================================
FILE: Kronos-master\webui\templates\index.html
SIZE: 45997
SHA256: 94995C6CF0B5E83053736B11024CC7103D67B8AE73E6BFA2D4091EA59EBC4E99
================================================================================
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kronos Financial Prediction Web UI</title>
    <script src="https://cdn.plot.ly/plotly-latest.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            color: #333;
        }

        .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 20px;
        }

        .header {
            text-align: center;
            margin-bottom: 30px;
            color: white;
        }

        .header h1 {
            font-size: 2.5rem;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }

        .header p {
            font-size: 1.1rem;
            opacity: 0.9;
        }

        .main-content {
            display: grid;
            grid-template-columns: 1fr 2fr;
            gap: 30px;
            margin-bottom: 30px;
        }

        .control-panel {
            background: white;
            border-radius: 15px;
            padding: 25px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
            height: fit-content;
        }

        .control-panel h2 {
            color: #4a5568;
            margin-bottom: 20px;
            font-size: 1.5rem;
            border-bottom: 2px solid #e2e8f0;
            padding-bottom: 10px;
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
            color: #4a5568;
        }

        .form-group select,
        .form-group input {
            width: 100%;
            padding: 12px;
            border: 2px solid #e2e8f0;
            border-radius: 8px;
            font-size: 14px;
            transition: border-color 0.3s ease;
        }

        .form-group select:focus,
        .form-group input:focus {
            outline: none;
            border-color: #667eea;
        }

        /* Prediction quality parameter styles */
        .form-group input[type="range"] {
            width: 70%;
            margin-right: 10px;
        }

        .form-group input[type="number"] {
            width: 100%;
        }

        .form-group span {
            display: inline-block;
            min-width: 40px;
            font-weight: 600;
            color: #667eea;
        }

        .form-text {
            font-size: 12px;
            color: #718096;
            margin-top: 5px;
        }

        .btn {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            padding: 12px 24px;
            border-radius: 8px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: transform 0.2s ease, box-shadow 0.2s ease;
            width: 100%;
            margin-bottom: 10px;
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }

        .btn:disabled {
            opacity: 0.6;
            cursor: not-allowed;
            transform: none;
        }

        .btn-secondary {
            background: linear-gradient(135deg, #718096 0%, #4a5568 100%);
        }

        .btn-success {
            background: linear-gradient(135deg, #48bb78 0%, #38a169 100%);
        }

        .btn-warning {
            background: linear-gradient(135deg, #ed8936 0%, #dd6b20 100%);
        }

        .status {
            padding: 15px;
            border-radius: 8px;
            margin-bottom: 20px;
            font-weight: 500;
        }

        .status.success {
            background: #c6f6d5;
            color: #22543d;
            border: 1px solid #9ae6b4;
        }

        .status.error {
            background: #fed7d7;
            color: #742a2a;
            border: 1px solid #feb2b2;
        }

        .status.info {
            background: #bee3f8;
            color: #2a4365;
            border: 1px solid #90cdf4;
        }

        .status.warning {
            background: #fef5e7;
            color: #744210;
            border: 1px solid #fbd38d;
        }

        .chart-container {
            background: white;
            border-radius: 15px;
            padding: 25px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }

        .chart-container h2 {
            color: #4a5568;
            margin-bottom: 20px;
            font-size: 1.5rem;
            border-bottom: 2px solid #e2e8f0;
            padding-bottom: 10px;
        }

        #chart {
            width: 100%;
            height: 600px;
        }

        .data-info {
            background: #f7fafc;
            border: 1px solid #e2e8f0;
            border-radius: 8px;
            padding: 15px;
            margin-bottom: 20px;
        }

        .data-info h3 {
            color: #4a5568;
            margin-bottom: 10px;
            font-size: 1.1rem;
        }

        .data-info p {
            margin-bottom: 5px;
            color: #4a5568;
        }

        .data-info strong {
            color: #2d3748;
        }

        /* Time window selector styles */
        .time-window-container {
            background: #f7fafc;
            border: 1px solid #e2e8f0;
            border-radius: 8px;
            padding: 20px;
            margin-bottom: 20px;
        }

        .time-window-container h3 {
            color: #4a5568;
            margin-bottom: 15px;
            font-size: 1.1rem;
        }

        .time-window-info {
            display: flex;
            justify-content: space-between;
            margin-bottom: 15px;
            font-size: 12px;
            color: #666;
        }

        .time-window-slider {
            position: relative;
            margin-bottom: 10px;
        }

        .slider-track {
            position: relative;
            height: 6px;
            background: #e2e8f0;
            border-radius: 3px;
            cursor: pointer;
        }

        .slider-handle {
            position: absolute;
            top: -7px;
            width: 20px;
            height: 20px;
            background: #667eea;
            border-radius: 50%;
            cursor: grab;
            border: 2px solid white;
            box-shadow: 0 2px 4px rgba(0,0,0,0.2);
            z-index: 10;
        }

        .slider-handle:hover {
            background: #5a67d8;
            transform: scale(1.1);
        }

        .slider-handle:active {
            cursor: grabbing;
        }

        .slider-selection {
            position: absolute;
            height: 6px;
            background: #48bb78;
            border-radius: 3px;
            top: 0;
        }

        .slider-labels {
            display: flex;
            justify-content: space-between;
            font-size: 11px;
            color: #999;
            margin-top: 5px;
        }

        /* Comparison analysis styles */
        .comparison-section {
            background: #f7fafc;
            border: 1px solid #e2e8f0;
            border-radius: 8px;
            padding: 20px;
            margin-top: 20px;
        }

        .comparison-section h3 {
            color: #4a5568;
            margin-bottom: 15px;
            font-size: 1.1rem;
        }

        .comparison-info {
            background: white;
            border: 1px solid #e2e8f0;
            border-radius: 6px;
            padding: 15px;
            margin-bottom: 15px;
        }

        .comparison-table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 15px;
        }

        .comparison-table th,
        .comparison-table td {
            border: 1px solid #e2e8f0;
            padding: 8px;
            text-align: center;
            font-size: 12px;
        }

        .comparison-table th {
            background: #f7fafc;
            font-weight: 600;
        }

        .error-stats {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 15px;
            margin-top: 15px;
        }

        .error-stat {
            background: white;
            border: 1px solid #e2e8f0;
            border-radius: 6px;
            padding: 15px;
            text-align: center;
        }

        .error-stat h4 {
            color: #4a5568;
            margin-bottom: 5px;
            font-size: 0.9rem;
        }

        .error-stat .value {
            font-size: 1.5rem;
            font-weight: 600;
            color: #667eea;
        }

        .error-stat .unit {
            font-size: 0.8rem;
            color: #718096;
        }

        .loading {
            display: none;
            text-align: center;
            padding: 20px;
        }

        .loading.show {
            display: block;
        }

        .spinner {
            border: 4px solid #f3f3f3;
            border-top: 4px solid #667eea;
            border-radius: 50%;
            width: 40px;
            height: 40px;
            animation: spin 1s linear infinite;
            margin: 0 auto 10px;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        .model-info {
            background: #e6fffa;
            border: 1px solid #81e6d9;
            border-radius: 8px;
            padding: 15px;
            margin-bottom: 20px;
        }

        .model-info h3 {
            color: #234e52;
            margin-bottom: 10px;
            font-size: 1.1rem;
        }

        .model-info p {
            margin-bottom: 5px;
            color: #234e52;
        }

        .model-info strong {
            color: #0f2027;
        }

        @media (max-width: 768px) {
            .main-content {
                grid-template-columns: 1fr;
            }
            
            .container {
                padding: 10px;
            }
            
            .header h1 {
                font-size: 2rem;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🚀 Kronos Financial Prediction Web UI</h1>
            <p>AI-based financial K-line data prediction analysis platform</p>
        </div>

        <div class="main-content">
            <div class="control-panel">
                <h2>🎯 Control Panel</h2>

                <!-- Model Selection -->
                <div class="form-group">
                    <label for="model-select">Select Model:</label>
                    <select id="model-select">
                        <option value="">Please load available models first</option>
                    </select>
                    <small class="form-text">Select the Kronos model to use</small>
                </div>

                <!-- Device Selection -->
                <div class="form-group">
                    <label for="device-select">Select Device:</label>
                    <select id="device-select">
                        <option value="cpu">CPU</option>
                        <option value="cuda">CUDA (NVIDIA GPU)</option>
                        <option value="mps">MPS (Apple Silicon)</option>
                    </select>
                    <small class="form-text">Select the device to run the model on</small>
                </div>

                <!-- Model Status -->
                <div id="model-status" class="status info" style="display: none;">
                    Model status information
                </div>

                <!-- Load Model Button -->
                <button id="load-model-btn" class="btn btn-secondary">
                    🔄 Load Model
                </button>

                <hr style="margin: 20px 0; border: 1px solid #e2e8f0;">

                <!-- Data File Selection -->
                <div class="form-group">
                    <label for="data-file-select">Select Data File:</label>
                    <select id="data-file-select">
                        <option value="">Please load data file list first</option>
                    </select>
                    <small class="form-text">Select K-line data file from data directory</small>
                </div>

                <button id="load-data-btn" class="btn btn-secondary">
                    📁 Load Data
                </button>

                <!-- Data Information Display -->
                <div id="data-info" class="data-info" style="display: none;">
                    <h3>📊 Data Information</h3>
                    <p><strong>Rows:</strong> <span id="data-rows">-</span></p>
                    <p><strong>Columns:</strong> <span id="data-cols">-</span></p>
                    <p><strong>Time Range:</strong> <span id="data-time-range">-</span></p>
                    <p><strong>Price Range:</strong> <span id="data-price-range">-</span></p>
                    <p><strong>Time Frequency:</strong> <span id="data-timeframe">-</span></p>
                    <p><strong>Prediction Columns:</strong> <span id="data-prediction-cols">-</span></p>
                </div>

                <hr style="margin: 20px 0; border: 1px solid #e2e8f0;">

                <!-- Time Window Selector -->
                <div class="time-window-container">
                    <h3>⏰ Time Window Selection</h3>
                    <div class="time-window-info">
                        <span id="window-start">Start: --</span>
                        <span id="window-end">End: --</span>
                        <span id="window-size">Window Size: 400+120=520 data points</span>
                    </div>
                    
                    <div class="time-window-slider">
                        <div class="slider-track">
                            <div class="slider-handle start-handle" id="start-handle"></div>
                            <div class="slider-selection" id="slider-selection"></div>
                            <div class="slider-handle end-handle" id="end-handle"></div>
                        </div>
                        <div class="slider-labels">
                            <span id="min-label">Earliest</span>
                            <span id="max-label">Latest</span>
                        </div>
                    </div>
                    
                    <small class="form-text">Drag slider to select time window position for 520 data points, green area represents fixed 400+120 data point range</small>
                </div>

                <!-- Prediction Parameters -->
                <div class="form-group">
                    <label for="lookback">Lookback Window Size:</label>
                    <input type="number" id="lookback" value="400" readonly>
                    <small class="form-text">Fixed at 400 data points</small>
                </div>

                <div class="form-group">
                    <label for="pred-len">Prediction Length:</label>
                    <input type="number" id="pred-len" value="120" readonly>
                    <small class="form-text">Fixed at 120 data points</small>
                </div>

                <!-- Prediction Quality Parameters -->
                <div class="form-group">
                    <label for="temperature">Prediction Temperature (T):</label>
                    <input type="range" id="temperature" value="1.0" min="0.1" max="2.0" step="0.1">
                    <span id="temperature-value">1.0</span>
                    <small class="form-text">Controls prediction randomness, higher values make predictions more diverse, lower values make predictions more conservative</small>
                </div>

                <div class="form-group">
                    <label for="top-p">Nucleus Sampling Parameter (top_p):</label>
                    <input type="range" id="top-p" value="0.9" min="0.1" max="1.0" step="0.1">
                    <span id="top-p-value">0.9</span>
                    <small class="form-text">Controls prediction diversity, higher values consider broader probability distributions</small>
                </div>

                <div class="form-group">
                    <label for="sample-count">Sample Count:</label>
                    <input type="number" id="sample-count" value="1" min="1" max="5" step="1">
                    <small class="form-text">Generate multiple prediction samples to improve quality (recommended 1-3)</small>
                </div>

                <button id="predict-btn" class="btn btn-success" disabled>
                    🔮 Start Prediction
                </button>

                <!-- Loading Status -->
                <div id="loading" class="loading">
                    <div class="spinner"></div>
                    <p>Processing, please wait...</p>
                </div>
            </div>

            <div class="chart-container">
                <h2>📈 Prediction Results Chart</h2>
                <div id="chart"></div>
                
                <!-- Comparison Analysis -->
                <div id="comparison-section" class="comparison-section" style="display: none;">
                    <h3>📊 Prediction vs Actual Data Comparison</h3>
                    <div id="comparison-info" class="comparison-info">
                        <p><strong>Prediction Type:</strong> <span id="prediction-type">-</span></p>
                        <p><strong>Comparison Data:</strong> <span id="comparison-data">-</span></p>
                    </div>
                    
                    <div class="error-stats">
                        <div class="error-stat">
                            <h4>Mean Absolute Error</h4>
                            <div class="value" id="mae">-</div>
                            <div class="unit">Price Units</div>
                        </div>
                        <div class="error-stat">
                            <h4>Root Mean Square Error</h4>
                            <div class="value" id="rmse">-</div>
                            <div class="unit">Price Units</div>
                        </div>
                        <div class="error-stat">
                            <h4>Mean Absolute Percentage Error</h4>
                            <div class="value" id="mape">-</div>
                            <div class="unit">%</div>
                        </div>
                    </div>
                    
                    <div class="error-details">
                        <h4>Detailed Comparison Data:</h4>
                        <div style="max-height: 300px; overflow-y: auto;">
                            <table class="comparison-table">
                                <thead>
                                    <tr>
                                        <th>Time</th>
                                        <th>Actual Open</th>
                                        <th>Predicted Open</th>
                                        <th>Actual High</th>
                                        <th>Predicted High</th>
                                        <th>Actual Low</th>
                                        <th>Predicted Low</th>
                                        <th>Actual Close</th>
                                        <th>Predicted Close</th>
                                    </tr>
                                </thead>
                                <tbody id="comparison-tbody">
                                </tbody>
                            </table>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script>
        // Global variables
        let currentDataFile = null;
        let currentDataInfo = null;
        let availableModels = [];
        let modelLoaded = false;

        // Initialize after page loads
        document.addEventListener('DOMContentLoaded', function() {
            initializeApp();
        });

        // Initialize application
        async function initializeApp() {
            console.log('🚀 Initializing Kronos Web UI...');
            
            // Load available models
            await loadAvailableModels();
            
            // Load data file list
            await loadDataFiles();
            
            // Set up event listeners
            setupEventListeners();
            
            // Initialize time slider
            initializeTimeSlider();
            
            console.log('✅ Application initialization completed');
        }

        // Load available models
        async function loadAvailableModels() {
            try {
                const response = await axios.get('/api/available-models');
                if (response.data.model_available) {
                    availableModels = response.data.models;
                    populateModelSelect();
                    console.log('✅ Available models loaded successfully:', availableModels);
                } else {
                    console.warn('⚠️ Kronos model library not available');
                    showStatus('warning', 'Kronos model library not available, will use simulated prediction');
                }
            } catch (error) {
                console.error('❌ Failed to load available models:', error);
                showStatus('error', 'Failed to load available models');
            }
        }

        // Populate model selection dropdown
        function populateModelSelect() {
            const modelSelect = document.getElementById('model-select');
            modelSelect.innerHTML = '<option value="">Please select model</option>';
            
            Object.entries(availableModels).forEach(([key, model]) => {
                const option = document.createElement('option');
                option.value = key;
                option.textContent = `${model.name} (${model.params}) - ${model.description}`;
                modelSelect.appendChild(option);
            });
        }

        // Load model
        async function loadModel() {
            const modelKey = document.getElementById('model-select').value;
            const device = document.getElementById('device-select').value;
            
            if (!modelKey) {
                showStatus('error', 'Please select a model to load');
                return;
            }
            
            try {
                showLoading(true);
                document.getElementById('load-model-btn').disabled = true;
                
                const response = await axios.post('/api/load-model', {
                    model_key: modelKey,
                    device: device
                });
                
                if (response.data.success) {
                    modelLoaded = true;
                    showStatus('success', response.data.message);
                    updateModelStatus();
                    document.getElementById('predict-btn').disabled = false;
                    console.log('✅ Model loaded successfully:', response.data.model_info);
                } else {
                    showStatus('error', response.data.error);
                }
            } catch (error) {
                console.error('❌ Model loading failed:', error);
                showStatus('error', `Model loading failed: ${error.response?.data?.error || error.message}`);
            } finally {
                showLoading(false);
                document.getElementById('load-model-btn').disabled = false;
            }
        }

        // Update model status
        async function updateModelStatus() {
            try {
                const response = await axios.get('/api/model-status');
                const status = response.data;
                
                if (status.loaded) {
                    showStatus('success', `Model loaded: ${status.current_model.name} on ${status.current_model.device}`);
                } else if (status.available) {
                    showStatus('info', 'Model available but not loaded');
                } else {
                    showStatus('warning', 'Model library not available');
                }
            } catch (error) {
                console.error('❌ Failed to get model status:', error);
            }
        }

        // Load data file list
        async function loadDataFiles() {
            try {
                const response = await axios.get('/api/data-files');
                const dataFiles = response.data;
                
                const dataFileSelect = document.getElementById('data-file-select');
                dataFileSelect.innerHTML = '<option value="">Please select data file</option>';
                
                dataFiles.forEach(file => {
                    const option = document.createElement('option');
                    option.value = file.path;
                    option.textContent = `${file.name} (${file.size})`;
                    dataFileSelect.appendChild(option);
                });
                
                console.log('✅ Data file list loaded successfully:', dataFiles);
            } catch (error) {
                console.error('❌ Failed to load data file list:', error);
                showStatus('error', 'Failed to load data file list');
            }
        }

        // Load data file
        async function loadData() {
            const filePath = document.getElementById('data-file-select').value;
            
            if (!filePath) {
                showStatus('error', 'Please select a data file to load');
                return;
            }
            
            try {
                showLoading(true);
                document.getElementById('load-data-btn').disabled = true;
                
                const response = await axios.post('/api/load-data', {
                    file_path: filePath
                });
                
                if (response.data.success) {
                    currentDataFile = filePath;
                    currentDataInfo = response.data.data_info;
                    showDataInfo(response.data.data_info);
                    showStatus('success', response.data.message);
                    
                    // Update prediction button status
                    if (modelLoaded) {
                        document.getElementById('predict-btn').disabled = false;
                    }
                    
                    console.log('✅ Data loaded successfully:', response.data.data_info);
                } else {
                    showStatus('error', response.data.error);
                }
            } catch (error) {
                console.error('❌ Data loading failed:', error);
                showStatus('error', `Data loading failed: ${error.response?.data?.error || error.message}`);
            } finally {
                showLoading(false);
                document.getElementById('load-data-btn').disabled = false;
            }
        }

        // Display data information
        function showDataInfo(dataInfo) {
            document.getElementById('data-info').style.display = 'block';
            document.getElementById('data-rows').textContent = dataInfo.rows;
            document.getElementById('data-cols').textContent = dataInfo.columns.length;
            document.getElementById('data-time-range').textContent = `${dataInfo.start_date} to ${dataInfo.end_date}`;
            document.getElementById('data-price-range').textContent = `${dataInfo.price_range.min.toFixed(4)} - ${dataInfo.price_range.max.toFixed(4)}`;
            document.getElementById('data-timeframe').textContent = dataInfo.timeframe;
            document.getElementById('data-prediction-cols').textContent = dataInfo.prediction_columns.join(', ');
            
            // Initialize time window slider
            initializeTimeWindowSlider(dataInfo);
        }

                    // Time window slider related variables
        let sliderData = null;
        let isDragging = false;
        let currentHandle = null;

        // Initialize time window slider
        function initializeTimeSlider() {
            // Set up slider event listeners
            setupSliderEventListeners();
        }

        // Set up slider event listeners
        function setupSliderEventListeners() {
            const startHandle = document.getElementById('start-handle');
            const endHandle = document.getElementById('end-handle');
            const track = document.querySelector('.slider-track');
            
            // Start dragging
            startHandle.addEventListener('mousedown', (e) => {
                isDragging = true;
                currentHandle = 'start';
                e.preventDefault();
            });
            
            endHandle.addEventListener('mousedown', (e) => {
                isDragging = true;
                currentHandle = 'end';
                e.preventDefault();
            });
            
            // Dragging
            document.addEventListener('mousemove', (e) => {
                if (!isDragging) return;
                
                const rect = track.getBoundingClientRect();
                const x = e.clientX - rect.left;
                const percentage = Math.max(0, Math.min(1, x / rect.width));
                
                if (currentHandle === 'start') {
                    updateStartHandle(percentage);
                } else if (currentHandle === 'end') {
                    updateEndHandle(percentage);
                }
                
                updateSliderFromHandles();
            });
            
            // End dragging
            document.addEventListener('mouseup', () => {
                isDragging = false;
                currentHandle = null;
            });
            
            // Click track to set position directly
            track.addEventListener('click', (e) => {
                const rect = track.getBoundingClientRect();
                const x = e.clientX - rect.left;
                const percentage = Math.max(0, Math.min(1, x / rect.width));
                
                // Determine which handle is closer to the click position
                const startHandle = document.getElementById('start-handle');
                const endHandle = document.getElementById('end-handle');
                const startRect = startHandle.getBoundingClientRect();
                const endRect = endHandle.getBoundingClientRect();
                
                if (Math.abs(x - (startRect.left - rect.left)) < Math.abs(x - (endRect.left - rect.left))) {
                    updateStartHandle(percentage);
                } else {
                    updateEndHandle(percentage);
                }
                
                updateSliderFromHandles();
            });
        }

        // Update start handle position
        function updateStartHandle(percentage) {
            const startHandle = document.getElementById('start-handle');
            const selection = document.getElementById('slider-selection');
            
            // Fixed window size of 520 data points
            const windowSize = 520;
            const totalRows = sliderData ? sliderData.totalRows : 1000;
            const windowPercentage = windowSize / totalRows;
            
            // Ensure start handle doesn't cause window to exceed data range
            if (percentage + windowPercentage > 1) {
                percentage = 1 - windowPercentage;
            }
            
            startHandle.style.left = (percentage * 100) + '%';
            selection.style.left = (percentage * 100) + '%';
            selection.style.width = (windowPercentage * 100) + '%';
            
            // Automatically adjust end handle position to maintain fixed window size
            const endHandle = document.getElementById('end-handle');
            endHandle.style.left = ((percentage + windowPercentage) * 100) + '%';
        }

        // Update end handle position
        function updateEndHandle(percentage) {
            const endHandle = document.getElementById('end-handle');
            const selection = document.getElementById('slider-selection');
            
            // Fixed window size of 520 data points
            const windowSize = 520;
            const totalRows = sliderData ? sliderData.totalRows : 1000;
            const windowPercentage = windowSize / totalRows;
            
            // Ensure end handle doesn't cause window to exceed data range
            if (percentage - windowPercentage < 0) {
                percentage = windowPercentage;
            }
            
            endHandle.style.left = (percentage * 100) + '%';
            selection.style.left = ((percentage - windowPercentage) * 100) + '%';
            selection.style.width = (windowPercentage * 100) + '%';
            
            // Automatically adjust start handle position to maintain fixed window size
            const startHandle = document.getElementById('start-handle');
            startHandle.style.left = ((percentage - windowPercentage) * 100) + '%';
        }

        // Update slider display based on handle positions
        function updateSliderFromHandles() {
            const startHandle = document.getElementById('start-handle');
            const endHandle = document.getElementById('end-handle');
            
            const startPercentage = parseFloat(startHandle.style.left) / 100;
            const endPercentage = parseFloat(endHandle.style.left) / 100;
            
            if (!sliderData) return;
            
            // Calculate selected time range
            const totalTime = sliderData.endDate.getTime() - sliderData.startDate.getTime();
            const startTime = sliderData.startDate.getTime() + (totalTime * startPercentage);
            const endTime = sliderData.startDate.getTime() + (totalTime * endPercentage);
            
            const startDate = new Date(startTime);
            const endDate = new Date(endTime);
            
            // Update display information
            document.getElementById('window-start').textContent = `Start: ${startDate.toLocaleDateString()}`;
            document.getElementById('window-end').textContent = `End: ${endDate.toLocaleDateString()}`;
            
            // Display fixed window size
            document.getElementById('window-size').textContent = `Window Size: 400 + 120 = 520 data points (fixed)`;
            
            // Input field values remain fixed
            document.getElementById('lookback').value = 400;
            document.getElementById('pred-len').value = 120;
        }

        // Update slider based on input fields
        function updateSliderFromInputs() {
            if (!sliderData) return;
            
            // Fixed window size: 400 + 120 = 520 data points
            const lookback = 400;
            const predLen = 120;
            const windowSize = lookback + predLen; // Fixed at 520
            
            // Calculate slider position
            const totalRows = sliderData.totalRows;
            
            if (windowSize > totalRows) {
                // If window size exceeds total data amount, show error
                showStatus('error', `Insufficient data, need at least ${windowSize} data points, currently only ${totalRows} available`);
                return;
            }
            
            // Calculate slider position (default select first half of data)
            const startPercentage = 0.1; // Start from 10%
            const endPercentage = startPercentage + (windowSize / totalRows);
            
            // Update handle positions
            updateStartHandle(startPercentage);
            updateEndHandle(endPercentage);
            
            // Update display information
            updateSliderFromHandles();
        }

        // Initialize time window slider
        function initializeTimeWindowSlider(dataInfo) {
            sliderData = {
                startDate: new Date(dataInfo.start_date),
                endDate: new Date(dataInfo.end_date),
                totalRows: dataInfo.rows,
                timeframe: dataInfo.timeframe
            };
            
            // Set slider labels
            document.getElementById('min-label').textContent = dataInfo.start_date.split('T')[0];
            document.getElementById('max-label').textContent = dataInfo.end_date.split('T')[0];
            
            // Initialize slider position
            updateSliderFromInputs();
        }

        // Start prediction
        async function startPrediction() {
            if (!currentDataFile) {
                showStatus('error', 'Please load data file first');
                return;
            }
            
            if (!modelLoaded) {
                showStatus('error', 'Please load model first');
                return;
            }
            
            try {
                showLoading(true);
                document.getElementById('predict-btn').disabled = true;
                
                const lookback = parseInt(document.getElementById('lookback').value);
                const predLen = parseInt(document.getElementById('pred-len').value);
                
                // Get selected time range from time window slider
                const startHandle = document.getElementById('start-handle');
                const startPercentage = parseFloat(startHandle.style.left) / 100;
                
                if (!sliderData) {
                    showStatus('error', 'Time window slider not initialized');
                    return;
                }
                
                // Calculate selected time range
                const totalTime = sliderData.endDate.getTime() - sliderData.startDate.getTime();
                const startTime = sliderData.startDate.getTime() + (totalTime * startPercentage);
                const startDate = new Date(startTime);
                
                // Get prediction quality parameters
                const temperature = parseFloat(document.getElementById('temperature').value);
                const topP = parseFloat(document.getElementById('top-p').value);
                const sampleCount = parseInt(document.getElementById('sample-count').value);
                
                let predictionParams = {
                    file_path: currentDataFile,
                    lookback: lookback,
                    pred_len: predLen,
                    start_date: startDate.toISOString().slice(0, 16), // Format as YYYY-MM-DDTHH:MM
                    temperature: temperature,
                    top_p: topP,
                    sample_count: sampleCount
                };
                
                console.log('🚀 Starting prediction, parameters:', predictionParams);
                
                const response = await axios.post('/api/predict', predictionParams);
                
                if (response.data.success) {
                    // Display prediction results
                    displayPredictionResult(response.data);
                    showStatus('success', response.data.message);
                } else {
                    showStatus('error', response.data.error);
                }
            } catch (error) {
                console.error('❌ Prediction failed:', error);
                showStatus('error', `Prediction failed: ${error.response?.data?.error || error.message}`);
            } finally {
                showLoading(false);
                document.getElementById('predict-btn').disabled = false;
            }
        }

        // Display prediction results
        function displayPredictionResult(result) {
            // Display chart
            const chartData = JSON.parse(result.chart);
            Plotly.newPlot('chart', chartData.data, chartData.layout);
            
            // Display comparison analysis (if actual data exists)
            if (result.has_comparison) {
                displayComparisonAnalysis(result);
            } else {
                document.getElementById('comparison-section').style.display = 'none';
            }
        }

        // Display comparison analysis
        function displayComparisonAnalysis(result) {
            document.getElementById('comparison-section').style.display = 'block';
            
            // Update comparison information
            document.getElementById('prediction-type').textContent = result.prediction_type;
            document.getElementById('comparison-data').textContent = `${result.actual_data.length} actual data points`;
            
            // Calculate error statistics
            const errorStats = getPredictionQuality(result.prediction_results, result.actual_data);
            
            // Display error statistics
            document.getElementById('mae').textContent = errorStats.mae.toFixed(4);
            document.getElementById('rmse').textContent = errorStats.rmse.toFixed(4);
            document.getElementById('mape').textContent = errorStats.mape.toFixed(2);
            
            // Fill comparison table
            fillComparisonTable(result.prediction_results, result.actual_data);
        }

        // Calculate prediction quality metrics
        function getPredictionQuality(predictions, actuals) {
            if (!predictions || !actuals || predictions.length === 0 || actuals.length === 0) {
                return { mae: 0, rmse: 0, mape: 0 };
            }
            
            const minLen = Math.min(predictions.length, actuals.length);
            let mae = 0, rmse = 0, mape = 0;
            
            for (let i = 0; i < minLen; i++) {
                const pred = predictions[i];
                const act = actuals[i];
                
                // Use closing price to calculate errors
                const error = Math.abs(pred.close - act.close);
                const percentError = (error / act.close) * 100;
                
                mae += error;
                rmse += error * error;
                mape += percentError;
            }
            
            mae /= minLen;
            rmse = Math.sqrt(rmse / minLen);
            mape /= minLen;
            
            return { mae, rmse, mape };
        }

                    // Fill comparison table
        function fillComparisonTable(predictions, actuals) {
            const tbody = document.getElementById('comparison-tbody');
            tbody.innerHTML = '';
            
            const minLen = Math.min(predictions.length, actuals.length);
            
            for (let i = 0; i < minLen; i++) {
                const pred = predictions[i];
                const act = actuals[i];
                
                const row = document.createElement('tr');
                row.innerHTML = `
                    <td>${new Date(pred.timestamp).toLocaleString()}</td>
                    <td>${act.open.toFixed(4)}</td>
                    <td>${pred.open.toFixed(4)}</td>
                    <td>${act.high.toFixed(4)}</td>
                    <td>${pred.high.toFixed(4)}</td>
                    <td>${act.low.toFixed(4)}</td>
                    <td>${pred.low.toFixed(4)}</td>
                    <td>${act.close.toFixed(4)}</td>
                    <td>${pred.close.toFixed(4)}</td>
                `;
                tbody.appendChild(row);
            }
        }

        // Set up event listeners
        function setupEventListeners() {
            // Load model button
            document.getElementById('load-model-btn').addEventListener('click', loadModel);
            
            // Load data button
            document.getElementById('load-data-btn').addEventListener('click', loadData);
            
            // Prediction button
            document.getElementById('predict-btn').addEventListener('click', startPrediction);
            
            // Prediction quality parameter sliders
            document.getElementById('temperature').addEventListener('input', function() {
                document.getElementById('temperature-value').textContent = this.value;
            });
            
            document.getElementById('top-p').addEventListener('input', function() {
                document.getElementById('top-p-value').textContent = this.value;
            });
            
            // Update slider when lookback window size changes
            document.getElementById('lookback').addEventListener('input', updateSliderFromInputs);
            document.getElementById('pred-len').addEventListener('input', updateSliderFromInputs);
        }

        // Display status information
        function showStatus(type, message) {
            const statusDiv = document.getElementById('model-status');
            statusDiv.className = `status ${type}`;
            statusDiv.textContent = message;
            statusDiv.style.display = 'block';
            
            // Auto-hide
            setTimeout(() => {
                statusDiv.style.display = 'none';
            }, 5000);
        }

        // Show/hide loading status
        function showLoading(show) {
            const loadingDiv = document.getElementById('loading');
            if (show) {
                loadingDiv.classList.add('show');
            } else {
                loadingDiv.classList.remove('show');
            }
        }
    </script>
</body>
</html>



================================================================================
FILE: liquidation_scanner.py
SIZE: 7161
SHA256: BAA35897E21D436D6B488F3AD3D511F4B053A93EB723C5D474DC22F2E5DFBF1F
================================================================================
# liquidation_scanner.py
import json
import time
import urllib.request

SYMBOL = "BTCUSDT"
BINANCE_API = "https://fapi.binance.com"

_cache = {"zones": None, "last_update": 0}
CACHE_TTL_SEC = 60


def fetch_trades(limit=500):
    try:
        url = f"{BINANCE_API}/fapi/v1/trades?symbol={SYMBOL}&limit={limit}"
        req = urllib.request.Request(url, headers={"User-Agent": "Mozilla/5.0"})
        with urllib.request.urlopen(req, timeout=10) as r:
            return json.loads(r.read().decode())
    except Exception as e:
        print(f"⚠️ trades fetch: {e}", flush=True)
        return []


def fetch_oi():
    try:
        url = f"{BINANCE_API}/fapi/v1/openInterest?symbol={SYMBOL}"
        req = urllib.request.Request(url, headers={"User-Agent": "Mozilla/5.0"})
        with urllib.request.urlopen(req, timeout=10) as r:
            d = json.loads(r.read().decode())
        return float(d.get("openInterest", 0))
    except Exception:
        return 0


def fetch_funding():
    try:
        url = f"{BINANCE_API}/fapi/v1/premiumIndex?symbol={SYMBOL}"
        req = urllib.request.Request(url, headers={"User-Agent": "Mozilla/5.0"})
        with urllib.request.urlopen(req, timeout=10) as r:
            d = json.loads(r.read().decode())
        return float(d.get("lastFundingRate", 0))
    except Exception:
        return 0


def fetch_klines(limit=100):
    try:
        url = f"{BINANCE_API}/fapi/v1/klines?symbol={SYMBOL}&interval=15m&limit={limit}"
        req = urllib.request.Request(url, headers={"User-Agent": "Mozilla/5.0"})
        with urllib.request.urlopen(req, timeout=10) as r:
            data = json.loads(r.read().decode())
        return [{
            "time": int(k[0]) // 1000,
            "open": float(k[1]), "high": float(k[2]),
            "low": float(k[3]), "close": float(k[4]),
            "volume": float(k[5]),
        } for k in data]
    except Exception:
        return []


def calc_atr(candles, period=14):
    if len(candles) < period + 1:
        return 0
    trs = []
    for i in range(1, len(candles)):
        h, l, pc = candles[i]["high"], candles[i]["low"], candles[i-1]["close"]
        trs.append(max(h - l, abs(h - pc), abs(l - pc)))
    return sum(trs[-period:]) / period if len(trs) >= period else 0


def get_liquidation_zones(force_refresh=False):
    now = time.time()
    if not force_refresh and _cache["zones"] and (now - _cache["last_update"] < CACHE_TTL_SEC):
        return _cache["zones"]

    try:
        trades = fetch_trades(500)
        oi = fetch_oi()
        funding = fetch_funding()
        candles = fetch_klines(100)

        if not trades or not candles:
            return {"ok": False, "error": "no_data", "zones": []}

        atr = calc_atr(candles, 14)
        current_price = candles[-1]["close"]

        # 🆕 آستانه حجم داینامیک: ۱۵٪ از ATR به عنوان حداقل حجم معامله
        dynamic_threshold = max(5000, atr * 15) 
        
        long_liq = 0
        short_liq = 0
        long_prices = []
        short_prices = []

        for t in trades:
            px = float(t["price"])
            qty = float(t["qty"])
            usd = px * qty
            if usd < dynamic_threshold:
                continue
            if t["isBuyerMaker"]:
                long_liq += usd
                long_prices.append(px)
            else:
                short_liq += usd
                short_prices.append(px)

        zones = []
        
        # 🆕 تأثیر فاندینگ و OI بر قدرت
        # فاندینگ مثبت = فشار خرید (شورت‌ها تحت فشار) → قدرت شورت‌ها بیشتر میشه
        # فاندینگ منفی = فشار فروش (لانگ‌ها تحت فشار) → قدرت لانگ‌ها بیشتر میشه
        funding_boost_long = 1.0 + max(0, -funding * 100)
        funding_boost_short = 1.0 + max(0, funding * 100)
        
        # OI بالا = نوسان‌پذیری بالا
        oi_boost = 1.0 + min(0.5, oi / 100000)

        if long_prices:
            avg = sum(long_prices) / len(long_prices)
            strength = min(1.0, (long_liq * funding_boost_long * oi_boost) / 1_000_000)
            zones.append({
                "price": round(avg, 2), "side": "LONG", "usd": long_liq,
                "count": len(long_prices),
                "strength": round(strength, 3),
                "distance_pct": round(abs(avg - current_price) / current_price * 100, 2),
                "direction": "below" if avg < current_price else "above",
            })
            
        if short_prices:
            avg = sum(short_prices) / len(short_prices)
            strength = min(1.0, (short_liq * funding_boost_short * oi_boost) / 1_000_000)
            zones.append({
                "price": round(avg, 2), "side": "SHORT", "usd": short_liq,
                "count": len(short_prices),
                "strength": round(strength, 3),
                "distance_pct": round(abs(avg - current_price) / current_price * 100, 2),
                "direction": "above" if avg > current_price else "below",
            })

        # ATR-based levels
        if atr > 0:
            zones.append({
                "price": round(current_price + atr * 2, 2), "side": "SHORT",
                "usd": 50000, "count": 1, "strength": 0.3,
                "distance_pct": round(atr * 2 / current_price * 100, 2),
                "direction": "above",
            })
            zones.append({
                "price": round(current_price - atr * 2, 2), "side": "LONG",
                "usd": 50000, "count": 1, "strength": 0.3,
                "distance_pct": round(atr * 2 / current_price * 100, 2),
                "direction": "below",
            })

        zones.sort(key=lambda z: z["strength"], reverse=True)

        result = {
            "ok": True, "symbol": SYMBOL, "current_price": current_price,
            "zones": zones, "total_zones": len(zones),
            "long_liq_usd": long_liq, "short_liq_usd": short_liq,
            "funding": funding, "open_interest": oi,
            "atr": round(atr, 2), "at": int(now * 1000),
        }

        _cache["zones"] = result
        _cache["last_update"] = now
        print(f"✅ LIQ: LONG=${long_liq/1000:.0f}k SHORT=${short_liq/1000:.0f}k · {len(zones)} zones · thresh=${dynamic_threshold:.0f}", flush=True)
        return result

    except Exception as e:
        print(f"❌ LIQ error: {e}", flush=True)
        import traceback
        traceback.print_exc()
        return {"ok": False, "error": str(e), "zones": []}


def get_price_proximity_zones(current_price, threshold_pct=0.5):
    result = get_liquidation_zones()
    if not result.get("ok"):
        return []
    prox = []
    for z in result.get("zones", []):
        dist = abs(z["price"] - current_price) / current_price * 100
        if dist <= threshold_pct:
            prox.append({**z, "distance_pct": round(dist, 2)})
    return prox


================================================================================
FILE: lstm_forecaster.py
SIZE: 11543
SHA256: 4A7836EC0BEB68B3205E252B52D2AABFBC12FE744F001425B24EBFF8C7D56B51
================================================================================
# lstm_forecaster.py
"""LSTM OHLC forecaster with leakage-safe chronological training and safe checkpoints."""
import json
import os
import urllib.request

import numpy as np
import torch
import torch.nn as nn
from torch.utils.data import DataLoader, TensorDataset


class LSTMPredictor(nn.Module):
    def __init__(self, input_size=5, hidden_size=64, num_layers=2, output_size=4):
        super().__init__()
        self.lstm = nn.LSTM(input_size, hidden_size, num_layers, batch_first=True, dropout=0.2)
        self.fc = nn.Linear(hidden_size, output_size)

    def forward(self, x):
        out, _ = self.lstm(x)
        return self.fc(out[:, -1, :])


BASE_DIR = os.path.dirname(os.path.abspath(__file__))
MODEL_PATH = os.path.join(BASE_DIR, "lstm_model.pth")
SEQ_LEN = 30
DEVICE = torch.device("cuda" if torch.cuda.is_available() else "cpu")


def fetch_training_data(symbol="BTCUSDT", limit=1000):
    """Fetch public 15m futures candles. No exchange account credentials are used."""
    try:
        url = f"https://fapi.binance.com/fapi/v1/klines?symbol={symbol}&interval=15m&limit={limit}"
        req = urllib.request.Request(url, headers={"User-Agent": "BitKingPro/1.0"})
        with urllib.request.urlopen(req, timeout=15) as response:
            data = json.loads(response.read().decode())
        return [{"open": float(k[1]), "high": float(k[2]), "low": float(k[3]),
                 "close": float(k[4]), "volume": float(k[5])} for k in data]
    except Exception as exc:
        print(f"[LSTM] Training-data fetch failed: {exc}", flush=True)
        return []


def _price_matrix(candles):
    required = ("open", "high", "low", "close", "volume")
    rows = []
    for candle in candles:
        row = [float(candle[k]) for k in required]
        if not np.all(np.isfinite(row)):
            raise ValueError("Non-finite OHLCV value in training data")
        if row[1] < max(row[0], row[3]) or row[2] > min(row[0], row[3]) or row[1] < row[2]:
            raise ValueError("Invalid OHLC candle geometry in training data")
        rows.append(row)
    return np.asarray(rows, dtype=np.float64)


def _fit_norm(prices):
    min_val = prices.min(axis=0)
    max_val = prices.max(axis=0)
    range_val = max_val - min_val
    range_val[range_val == 0] = 1.0
    return (min_val, max_val, range_val)


def _make_windows(prices, seq_len, norm):
    min_val, _max_val, range_val = norm
    normalized = (prices - min_val) / range_val
    X, y = [], []
    for target_idx in range(seq_len, len(normalized)):
        X.append(normalized[target_idx-seq_len:target_idx])
        y.append(normalized[target_idx, :4])
    if not X:
        return None, None
    return np.asarray(X, dtype=np.float32), np.asarray(y, dtype=np.float32)


def prepare_data(candles, seq_len=SEQ_LEN):
    """Compatibility helper; fits a scaler on the supplied dataset.

    Training code below deliberately does NOT use this full-dataset fit for its
    test split. It fits on the training period only.
    """
    if len(candles) < seq_len + 1:
        return None, None, None
    prices = _price_matrix(candles)
    norm = _fit_norm(prices)
    X, y = _make_windows(prices, seq_len, norm)
    return X, y, norm


def _prepare_chronological_split(candles, seq_len=SEQ_LEN, train_fraction=0.8):
    """Fit normalization only on the training period; test labels start after split."""
    prices = _price_matrix(candles)
    split_idx = int(len(prices) * train_fraction)
    if split_idx <= seq_len or len(prices) - split_idx < 1:
        raise ValueError("Insufficient candles for chronological train/test split")
    train_prices = prices[:split_idx]
    norm = _fit_norm(train_prices)
    X_train, y_train = _make_windows(train_prices, seq_len, norm)
    # Prior training candles are valid historical context for the first test target.
    test_context = prices[split_idx-seq_len:]
    X_test, y_test = _make_windows(test_context, seq_len, norm)
    if X_train is None or X_test is None or len(X_train) < 1 or len(X_test) < 1:
        raise ValueError("Could not construct train/test windows")
    return X_train, y_train, X_test, y_test, norm, split_idx


def train_model():
    print("[LSTM] Fetching 15m training data...", flush=True)
    candles = fetch_training_data()
    if len(candles) < SEQ_LEN + 150:
        print(f"[LSTM] Insufficient training candles: {len(candles)}", flush=True)
        return False
    try:
        X_train, y_train, X_test, y_test, norm, split_idx = _prepare_chronological_split(candles)
    except Exception as exc:
        print(f"[LSTM] Data preparation failed: {exc}", flush=True)
        return False

    print(f"[LSTM] Train windows={len(X_train)}, test windows={len(X_test)}, raw split={split_idx}/{len(candles)}", flush=True)
    train_loader = DataLoader(TensorDataset(torch.from_numpy(X_train), torch.from_numpy(y_train)), batch_size=32, shuffle=True)
    test_loader = DataLoader(TensorDataset(torch.from_numpy(X_test), torch.from_numpy(y_test)), batch_size=32, shuffle=False)

    model = LSTMPredictor().to(DEVICE)
    criterion = nn.MSELoss()
    optimizer = torch.optim.Adam(model.parameters(), lr=0.001)
    best_loss = float("inf")
    for epoch in range(20):
        model.train()
        for xb, yb in train_loader:
            xb, yb = xb.to(DEVICE), yb.to(DEVICE)
            optimizer.zero_grad(set_to_none=True)
            loss = criterion(model(xb), yb)
            loss.backward()
            torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
            optimizer.step()

        model.eval()
        losses = []
        with torch.no_grad():
            for xb, yb in test_loader:
                losses.append(criterion(model(xb.to(DEVICE)), yb.to(DEVICE)).item())
        val_loss = float(np.mean(losses)) if losses else float("inf")
        if (epoch + 1) % 5 == 0:
            print(f"[LSTM] Epoch {epoch+1}/20 · chronological test loss={val_loss:.6f}", flush=True)
        if np.isfinite(val_loss) and val_loss < best_loss:
            best_loss = val_loss
            # Store normalization as primitive lists, avoiding NumPy pickle globals.
            temp_path = MODEL_PATH + ".tmp"
            torch.save({
                "model_state": model.state_dict(),
                "norm": [np.asarray(v, dtype=np.float64).tolist() for v in norm],
                "seq_len": SEQ_LEN,
                "checkpoint_version": 2,
                "train_cutoff_index": split_idx,
                "validation_loss": best_loss,
            }, temp_path)
            os.replace(temp_path, MODEL_PATH)
    print(f"[LSTM] Model saved: {MODEL_PATH}", flush=True)
    return os.path.exists(MODEL_PATH)


def _safe_torch_load(path):
    """Load legacy NumPy-containing checkpoints without disabling weights_only."""
    # New checkpoints contain only tensors and primitive lists. Older supplied
    # checkpoints contain NumPy arrays; allowlist only the exact NumPy globals
    # needed to reconstruct ndarray/dtype values. Never fall back to unsafe pickle.
    if not hasattr(torch, "serialization") or not hasattr(torch.serialization, "safe_globals"):
        raise RuntimeError("This PyTorch version lacks safe_globals; upgrade PyTorch to >=2.6")
    multiarray = getattr(getattr(np, "_core", None), "multiarray", None)
    if multiarray is None:
        multiarray = np.core.multiarray
    safe = [multiarray._reconstruct, np.ndarray, np.dtype, type(np.dtype(np.float64)), type(np.dtype(np.float32))]
    with torch.serialization.safe_globals(safe):
        return torch.load(path, map_location=DEVICE, weights_only=True)


def _normalize_checkpoint_norm(norm):
    if not isinstance(norm, (tuple, list)) or len(norm) != 3:
        raise ValueError("Checkpoint normalization metadata is malformed")
    arrays = tuple(np.asarray(v, dtype=np.float64) for v in norm)
    if any(a.shape != (5,) or not np.all(np.isfinite(a)) for a in arrays):
        raise ValueError("Checkpoint normalization metadata has invalid shape or values")
    if np.any(arrays[2] <= 0):
        raise ValueError("Checkpoint normalization ranges must be positive")
    return arrays


def load_model():
    if not os.path.exists(MODEL_PATH):
        print(f"[LSTM] Checkpoint not found: {MODEL_PATH}; training required", flush=True)
        if not train_model():
            return None
    try:
        checkpoint = _safe_torch_load(MODEL_PATH)
        if not isinstance(checkpoint, dict) or "model_state" not in checkpoint:
            raise ValueError("Checkpoint is missing model_state")
        seq_len = int(checkpoint.get("seq_len", SEQ_LEN))
        if seq_len != SEQ_LEN:
            raise ValueError(f"Checkpoint seq_len={seq_len} does not match runtime seq_len={SEQ_LEN}")
        norm = _normalize_checkpoint_norm(checkpoint.get("norm"))
        model = LSTMPredictor().to(DEVICE)
        model.load_state_dict(checkpoint["model_state"], strict=True)
        model.eval()
        print(f"[LSTM] Checkpoint loaded safely (version={checkpoint.get('checkpoint_version', 'legacy')})", flush=True)
        return model, norm, seq_len
    except Exception as exc:
        print(f"[LSTM] Safe checkpoint load failed: {exc}", flush=True)
        return None


def predict_with_lstm(candles):
    loaded = load_model()
    if loaded is None:
        return {"ok": False, "status": "unavailable", "error": "model_not_loaded"}
    model, norm, seq_len = loaded
    if len(candles) < seq_len:
        return {"ok": False, "status": "unavailable", "error": "not_enough_candles"}
    try:
        prices = _price_matrix(candles[-seq_len:])
        min_val, _max_val, range_val = norm
        normalized = (prices - min_val) / range_val
        # Refuse extrapolation far outside the checkpoint's training domain.
        # The supplied legacy weights were trained around 75k-81k BTC, while
        # the included current cache is around 60k; returning that forecast as
        # valid would be materially misleading.
        price_domain = normalized[:, :4]
        if np.any(price_domain < -0.05) or np.any(price_domain > 1.05):
            return {
                "ok": False,
                "status": "out_of_training_domain",
                "error": "input_prices_outside_checkpoint_training_range",
                "training_price_range": {
                    "low": float(min_val[2]),
                    "high": float(_max_val[1]),
                },
                "observed_price_range": {
                    "low": float(np.min(prices[:, 2])),
                    "high": float(np.max(prices[:, 1])),
                },
                "action": "retrain_and_validate_lstm_on_recent_15m_data",
            }
        x = torch.from_numpy(normalized.astype(np.float32)).reshape(1, seq_len, 5).to(DEVICE)
        with torch.no_grad():
            output = model(x).cpu().numpy()[0]
        predicted = output * range_val[:4] + min_val[:4]
        o, h, low, c = map(float, predicted)
        # Preserve valid OHLC geometry in the returned candle.
        h = max(h, o, c)
        low = min(low, o, c)
        if not np.all(np.isfinite([o, h, low, c])) or low <= 0:
            raise ValueError("Model produced invalid OHLC values")
        return {"ok": True, "status": "ok", "forecast": {"open": o, "high": h, "low": low, "close": c}, "source": "lstm"}
    except Exception as exc:
        return {"ok": False, "status": "error", "error": str(exc)}


if __name__ == "__main__":
    result = predict_with_lstm(fetch_training_data(limit=100))
    print(json.dumps(result, indent=2, ensure_ascii=False))



================================================================================
FILE: main.py
SIZE: 7541
SHA256: 5EC44EAD03D68FAD1C6791FCAE4F4DE317082336D98D9BC84A38C0DEA16B8203
================================================================================
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
main.py — اجرای یک‌جا تمام سرویس‌های Tabdeal Pro Terminal

  python main.py

سرویس‌ها:
  • HTTP UI          → http://localhost:8000
  • proxy.py         → :8787  (Tabdeal REST proxy)
  • tabdeal-ws.py    → :8788  (Tabdeal WS bridge)
  • model-server.py  → :8790  (مدل‌های .pkl — اختیاری)

توقف: Ctrl+C
"""

from __future__ import annotations

import os
import sys
import time
import signal
import subprocess
from pathlib import Path

ROOT = Path(__file__).resolve().parent
os.chdir(ROOT)

# (نام نمایشی, دستور, اجباری؟, پورت)
SERVICES = [
    ("HTTP UI :8000",       [sys.executable, "-m", "http.server", "8000"], True,  8000),
    ("proxy.py :8787",      [sys.executable, "proxy.py"],                   False, 8787),
    ("tabdeal-ws.py :8788", [sys.executable, "tabdeal-ws.py"],              False, 8788),
    ("model-server.py :8790", [sys.executable, "model-server.py"],          False, 8790),
    ("brain_server.py :8791", [sys.executable, "brain_server.py"],          False, 8791),
]

procs: list[tuple[str, subprocess.Popen]] = []
_stopping = False


def log(msg: str) -> None:
    print(f"[main] {msg}", flush=True)


def start_one(name: str, cmd: list[str], required: bool) -> subprocess.Popen | None:
    script = cmd[1] if len(cmd) > 1 and cmd[1].endswith(".py") else None
    if script and not (ROOT / script).exists():
        if required:
            log(f"[ERR] فایل پیدا نشد: {script}")
            return None
        log(f"! رد شد (فایل نیست): {script}")
        return None

    try:
        # تب‌دیل-ws به websocket-client نیاز دارد
        if script == "tabdeal-ws.py":
            try:
                import websocket  # noqa: F401
            except ImportError:
                log("! tabdeal-ws نیاز به: pip install websocket-client — رد می‌شود")
                return None

        creationflags = 0
        if sys.platform == "win32":
            creationflags = subprocess.CREATE_NEW_PROCESS_GROUP  # type: ignore[attr-defined]

        env = os.environ.copy()
        # ویندوز: جلوگیری از UnicodeEncodeError روی cp1256
        env["PYTHONIOENCODING"] = "utf-8"
        env["PYTHONUTF8"] = "1"
        p = subprocess.Popen(
            cmd,
            cwd=str(ROOT),
            stdout=subprocess.PIPE,
            stderr=subprocess.STDOUT,
            text=True,
            encoding="utf-8",
            errors="replace",
            bufsize=1,
            env=env,
            creationflags=creationflags,
        )
        log(f"[OK] شروع شد: {name}  (pid={p.pid})")
        return p
    except Exception as e:
        log(f"[ERR] خطا در شروع {name}: {e}")
        if required:
            raise
        return None


def stop_all() -> None:
    global _stopping
    if _stopping:
        return
    _stopping = True
    log("در حال توقف سرویس‌ها…")
    for name, p in reversed(procs):
        if p.poll() is None:
            try:
                if sys.platform == "win32":
                    p.send_signal(signal.CTRL_BREAK_EVENT)  # type: ignore[attr-defined]
                else:
                    p.terminate()
            except Exception:
                pass
    time.sleep(0.8)
    for name, p in reversed(procs):
        if p.poll() is None:
            try:
                p.kill()
            except Exception:
                pass
            log(f"[stop] متوقف: {name}")
        else:
            log(f"[stop] تمام‌شده: {name}")


def on_signal(signum, frame) -> None:
    log(f"سیگنال {signum} دریافت شد")
    stop_all()
    sys.exit(0)


def pump_output() -> None:
    """چند خط خروجی هر پروسه را نشان بده (غیرمسدود تا حد ممکن)."""
    for name, p in procs:
        if p.stdout and p.poll() is None:
            try:
                # فقط اگر داده آماده باشد سخت نیست؛ readline ممکن است بلوکه شود
                # پس در حلقه اصلی با timeout کوتاه کار می‌کنیم — اینجا ساده می‌گذاریم
                pass
            except Exception:
                pass


def main() -> int:
    # ویندوز: خروجی کنسول UTF-8
    try:
        sys.stdout.reconfigure(encoding="utf-8", errors="replace")
        sys.stderr.reconfigure(encoding="utf-8", errors="replace")
    except Exception:
        pass
    os.environ["PYTHONIOENCODING"] = "utf-8"
    os.environ["PYTHONUTF8"] = "1"
    print("=" * 56)
    print("  Tabdeal Pro Terminal · Launcher")
    print("=" * 56)
    print(f"  پوشه: {ROOT}")
    print()

    signal.signal(signal.SIGINT, on_signal)
    signal.signal(signal.SIGTERM, on_signal)
    if sys.platform == "win32":
        try:
            signal.signal(signal.SIGBREAK, on_signal)  # type: ignore[attr-defined]
        except Exception:
            pass

    for name, cmd, required, port in SERVICES:
        p = start_one(name, cmd, required)
        if p is not None:
            procs.append((name, p))
        elif required:
            log("سرویس اجباری بالا نیامد — خروج")
            stop_all()
            return 1
        time.sleep(0.35)

    print()
    log("همه سرویس‌های موجود بالا آمدند.")
    log("توقف: Ctrl+C")
    # باز کردن مرورگر به‌صورت خودکار
    try:
        import webbrowser
        time.sleep(0.8)
        webbrowser.open("http://localhost:8000")
        log("مرورگر باز شد →  http://localhost:8000")
    except Exception as e:
        log(f"مرورگر باز نشد ({e}) — دستی بروید به http://localhost:8000")
    print("-" * 56)
    print("  پورت‌ها:")
    print("    UI           http://localhost:8000")
    print("    proxy        http://127.0.0.1:8787")
    print("    tabdeal-ws   http://127.0.0.1:8788")
    print("    model-server http://127.0.0.1:8790")
    print("    brain        http://127.0.0.1:8791")
    print("-" * 56)

    # حلقه نظارت — اگر سرویس اجباری مرد، خروج
    required_names = {s[0] for s in SERVICES if s[2]}
    try:
        while True:
            time.sleep(1.0)
            for name, p in list(procs):
                code = p.poll()
                if code is not None:
                    # یک خط آخر لاگ
                    try:
                        if p.stdout:
                            rest = p.stdout.read()
                            if rest:
                                for line in rest.strip().splitlines()[-5:]:
                                    print(f"  [{name}] {line}")
                    except Exception:
                        pass
                    log(f"! خارج شد: {name} (code={code})")
                    if name in required_names:
                        log("سرویس اجباری متوقف شد — خاموش‌سازی")
                        stop_all()
                        return code or 1
                    # اختیاری: از لیست بردار
                    procs[:] = [(n, pr) for n, pr in procs if n != name]
            if not procs:
                log("هیچ سرویسی باقی نماند")
                return 1
    except KeyboardInterrupt:
        stop_all()
        return 0


if __name__ == "__main__":
    sys.exit(main())



================================================================================
FILE: model\__init__.py
SIZE: 412
SHA256: F8F856CA3FEDADCAAC97E196BE23D1AEDA1C3C9FFE8903D66D43EA3BCAC6240C
================================================================================
from .kronos import KronosTokenizer, Kronos, KronosPredictor

model_dict = {
    'kronos_tokenizer': KronosTokenizer,
    'kronos': Kronos,
    'kronos_predictor': KronosPredictor
}


def get_model_class(model_name):
    if model_name in model_dict:
        return model_dict[model_name]
    else:
        print(f"Model {model_name} not found in model_dict")
        raise NotImplementedError





================================================================================
FILE: model\kronos.py
SIZE: 30133
SHA256: 0A5F90282E2039C2DE0771473419715C845DEF154896DBD0F5747837E6241032
================================================================================
import numpy as np
import pandas as pd
import torch
from huggingface_hub import PyTorchModelHubMixin
import sys

from tqdm import trange

sys.path.append("../")
from model.module import *


class KronosTokenizer(nn.Module, PyTorchModelHubMixin):
    """
    KronosTokenizer module for tokenizing input data using a hybrid quantization approach.

    This tokenizer utilizes a combination of encoder and decoder Transformer blocks
    along with the Binary Spherical Quantization (BSQuantizer) to compress and decompress input data.

    Args:
           d_in (int): Input dimension.
           d_model (int): Model dimension.
           n_heads (int): Number of attention heads.
           ff_dim (int): Feed-forward dimension.
           n_enc_layers (int): Number of encoder layers.
           n_dec_layers (int): Number of decoder layers.
           ffn_dropout_p (float): Dropout probability for feed-forward networks.
           attn_dropout_p (float): Dropout probability for attention mechanisms.
           resid_dropout_p (float): Dropout probability for residual connections.
           s1_bits (int): Number of bits for the pre token in BSQuantizer.
           s2_bits (int): Number of bits for the post token in BSQuantizer.
           beta (float): Beta parameter for BSQuantizer.
           gamma0 (float): Gamma0 parameter for BSQuantizer.
           gamma (float): Gamma parameter for BSQuantizer.
           zeta (float): Zeta parameter for BSQuantizer.
           group_size (int): Group size parameter for BSQuantizer.

    """

    def __init__(self, d_in, d_model, n_heads, ff_dim, n_enc_layers, n_dec_layers, ffn_dropout_p, attn_dropout_p, resid_dropout_p, s1_bits, s2_bits, beta, gamma0, gamma, zeta, group_size):

        super().__init__()
        self.d_in = d_in
        self.d_model = d_model
        self.n_heads = n_heads
        self.ff_dim = ff_dim
        self.enc_layers = n_enc_layers
        self.dec_layers = n_dec_layers
        self.ffn_dropout_p = ffn_dropout_p
        self.attn_dropout_p = attn_dropout_p
        self.resid_dropout_p = resid_dropout_p

        self.s1_bits = s1_bits
        self.s2_bits = s2_bits
        self.codebook_dim = s1_bits + s2_bits # Total dimension of the codebook after quantization
        self.embed = nn.Linear(self.d_in, self.d_model)
        self.head = nn.Linear(self.d_model, self.d_in)

        # Encoder Transformer Blocks
        self.encoder = nn.ModuleList([
            TransformerBlock(self.d_model, self.n_heads, self.ff_dim, self.ffn_dropout_p, self.attn_dropout_p, self.resid_dropout_p)
            for _ in range(self.enc_layers - 1)
        ])
        # Decoder Transformer Blocks
        self.decoder = nn.ModuleList([
            TransformerBlock(self.d_model, self.n_heads, self.ff_dim, self.ffn_dropout_p, self.attn_dropout_p, self.resid_dropout_p)
            for _ in range(self.dec_layers - 1)
        ])
        self.quant_embed = nn.Linear(in_features=self.d_model, out_features=self.codebook_dim) # Linear layer before quantization
        self.post_quant_embed_pre = nn.Linear(in_features=self.s1_bits, out_features=self.d_model) # Linear layer after quantization (pre part - s1 bits)
        self.post_quant_embed = nn.Linear(in_features=self.codebook_dim, out_features=self.d_model) # Linear layer after quantization (full codebook)
        self.tokenizer = BSQuantizer(self.s1_bits, self.s2_bits, beta, gamma0, gamma, zeta, group_size) # BSQuantizer module

    def forward(self, x):
        """
        Forward pass of the KronosTokenizer.

        Args:
            x (torch.Tensor): Input tensor of shape (batch_size, seq_len, d_in).

        Returns:
            tuple: A tuple containing:
                - tuple: (z_pre, z) - Reconstructed outputs from decoder with s1_bits and full codebook respectively,
                         both of shape (batch_size, seq_len, d_in).
                - torch.Tensor: bsq_loss - Loss from the BSQuantizer.
                - torch.Tensor: quantized - Quantized representation from BSQuantizer.
                - torch.Tensor: z_indices - Indices from the BSQuantizer.
        """
        z = self.embed(x)

        for layer in self.encoder:
            z = layer(z)

        z = self.quant_embed(z) # (B, T, codebook)

        bsq_loss, quantized, z_indices = self.tokenizer(z)

        quantized_pre = quantized[:, :, :self.s1_bits] # Extract the first part of quantized representation (s1_bits)
        z_pre = self.post_quant_embed_pre(quantized_pre)

        z = self.post_quant_embed(quantized)

        # Decoder layers (for pre part - s1 bits)
        for layer in self.decoder:
            z_pre = layer(z_pre)
        z_pre = self.head(z_pre)

        # Decoder layers (for full codebook)
        for layer in self.decoder:
            z = layer(z)
        z = self.head(z)

        return (z_pre, z), bsq_loss, quantized, z_indices

    def indices_to_bits(self, x, half=False):
        """
        Converts indices to bit representations and scales them.

        Args:
            x (torch.Tensor): Indices tensor.
            half (bool, optional): Whether to process only half of the codebook dimension. Defaults to False.

        Returns:
            torch.Tensor: Bit representation tensor.
        """
        if half:
            x1 = x[0] # Assuming x is a tuple of indices if half is True
            x2 = x[1]
            mask = 2 ** torch.arange(self.codebook_dim//2, device=x1.device, dtype=torch.long) # Create a mask for bit extraction
            x1 = (x1.unsqueeze(-1) & mask) != 0 # Extract bits for the first half
            x2 = (x2.unsqueeze(-1) & mask) != 0 # Extract bits for the second half
            x = torch.cat([x1, x2], dim=-1) # Concatenate the bit representations
        else:
            mask = 2 ** torch.arange(self.codebook_dim, device=x.device, dtype=torch.long) # Create a mask for bit extraction
            x = (x.unsqueeze(-1) & mask) != 0 # Extract bits

        x = x.float() * 2 - 1 # Convert boolean to bipolar (-1, 1)
        q_scale = 1. / (self.codebook_dim ** 0.5) # Scaling factor
        x = x * q_scale
        return x

    def encode(self, x, half=False):
        """
        Encodes the input data into quantized indices.

        Args:
            x (torch.Tensor): Input tensor of shape (batch_size, seq_len, d_in).
            half (bool, optional): Whether to use half quantization in BSQuantizer. Defaults to False.

        Returns:
            torch.Tensor: Quantized indices from BSQuantizer.
        """
        z = self.embed(x)
        for layer in self.encoder:
            z = layer(z)
        z = self.quant_embed(z)

        bsq_loss, quantized, z_indices = self.tokenizer(z, half=half, collect_metrics=False)
        return z_indices

    def decode(self, x, half=False):
        """
        Decodes quantized indices back to the input data space.

        Args:
            x (torch.Tensor): Quantized indices tensor.
            half (bool, optional): Whether the indices were generated with half quantization. Defaults to False.

        Returns:
            torch.Tensor: Reconstructed output tensor of shape (batch_size, seq_len, d_in).
        """
        quantized = self.indices_to_bits(x, half)
        z = self.post_quant_embed(quantized)
        for layer in self.decoder:
            z = layer(z)
        z = self.head(z)
        return z


class Kronos(nn.Module, PyTorchModelHubMixin):
    """
    Kronos Model.

    Args:
        s1_bits (int): Number of bits for pre tokens.
        s2_bits (int): Number of bits for post tokens.
        n_layers (int): Number of Transformer blocks.
        d_model (int): Dimension of the model's embeddings and hidden states.
        n_heads (int): Number of attention heads in the MultiheadAttention layers.
        ff_dim (int): Dimension of the feedforward network in the Transformer blocks.
        ffn_dropout_p (float): Dropout probability for the feedforward network.
        attn_dropout_p (float): Dropout probability for the attention layers.
        resid_dropout_p (float): Dropout probability for residual connections.
        token_dropout_p (float): Dropout probability for token embeddings.
        learn_te (bool): Whether to use learnable temporal embeddings.
    """

    def __init__(self, s1_bits, s2_bits, n_layers, d_model, n_heads, ff_dim, ffn_dropout_p, attn_dropout_p, resid_dropout_p, token_dropout_p, learn_te):
        super().__init__()
        self.s1_bits = s1_bits
        self.s2_bits = s2_bits
        self.n_layers = n_layers
        self.d_model = d_model
        self.n_heads = n_heads
        self.learn_te = learn_te
        self.ff_dim = ff_dim
        self.ffn_dropout_p = ffn_dropout_p
        self.attn_dropout_p = attn_dropout_p
        self.resid_dropout_p = resid_dropout_p
        self.token_dropout_p = token_dropout_p

        self.s1_vocab_size = 2 ** self.s1_bits
        self.token_drop = nn.Dropout(self.token_dropout_p)
        self.embedding = HierarchicalEmbedding(self.s1_bits, self.s2_bits, self.d_model)
        self.time_emb = TemporalEmbedding(self.d_model, self.learn_te)
        self.transformer = nn.ModuleList([
            TransformerBlock(self.d_model, self.n_heads, self.ff_dim, self.ffn_dropout_p, self.attn_dropout_p, self.resid_dropout_p)
            for _ in range(self.n_layers)
        ])
        self.norm = RMSNorm(self.d_model)
        self.dep_layer = DependencyAwareLayer(self.d_model)
        self.head = DualHead(self.s1_bits, self.s2_bits, self.d_model)
        self.apply(self._init_weights)

    def _init_weights(self, module):

        if isinstance(module, nn.Linear):
            nn.init.xavier_normal_(module.weight)
            if module.bias is not None:
                nn.init.zeros_(module.bias)
        elif isinstance(module, nn.Embedding):
            nn.init.normal_(module.weight, mean=0, std=self.embedding.d_model ** -0.5)
        elif isinstance(module, nn.LayerNorm):
            nn.init.ones_(module.weight)
            nn.init.zeros_(module.bias)
        elif isinstance(module, RMSNorm):
            nn.init.ones_(module.weight)

    def forward(self, s1_ids, s2_ids, stamp=None, padding_mask=None, use_teacher_forcing=False, s1_targets=None):
        """
        Args:
            s1_ids (torch.Tensor): Input tensor of s1 token IDs. Shape: [batch_size, seq_len]
            s2_ids (torch.Tensor): Input tensor of s2 token IDs. Shape: [batch_size, seq_len]
            stamp (torch.Tensor, optional): Temporal stamp tensor. Shape: [batch_size, seq_len]. Defaults to None.
            padding_mask (torch.Tensor, optional): Mask for padding tokens. Shape: [batch_size, seq_len]. Defaults to None.
            use_teacher_forcing (bool, optional): Whether to use teacher forcing for s1 decoding. Defaults to False.
            s1_targets (torch.Tensor, optional): Target s1 token IDs for teacher forcing. Shape: [batch_size, seq_len]. Defaults to None.

        Returns:
            Tuple[torch.Tensor, torch.Tensor]:
                - s1 logits: Logits for s1 token predictions. Shape: [batch_size, seq_len, s1_vocab_size]
                - s2_logits: Logits for s2 token predictions, conditioned on s1. Shape: [batch_size, seq_len, s2_vocab_size]
        """
        x = self.embedding([s1_ids, s2_ids])
        if stamp is not None:
            time_embedding = self.time_emb(stamp)
            x = x + time_embedding
        x = self.token_drop(x)

        for layer in self.transformer:
            x = layer(x, key_padding_mask=padding_mask)

        x = self.norm(x)

        s1_logits = self.head(x)

        if use_teacher_forcing:
            sibling_embed = self.embedding.emb_s1(s1_targets)
        else:
            s1_probs = F.softmax(s1_logits.detach(), dim=-1)
            sample_s1_ids = torch.multinomial(s1_probs.view(-1, self.s1_vocab_size), 1).view(s1_ids.shape)
            sibling_embed = self.embedding.emb_s1(sample_s1_ids)

        x2 = self.dep_layer(x, sibling_embed, key_padding_mask=padding_mask) # Dependency Aware Layer: Condition on s1 embeddings
        s2_logits = self.head.cond_forward(x2)
        return s1_logits, s2_logits

    def decode_s1(self, s1_ids, s2_ids, stamp=None, padding_mask=None):
        """
        Decodes only the s1 tokens.

        This method performs a forward pass to predict only s1 tokens. It returns the s1 logits
        and the context representation from the Transformer, which can be used for subsequent s2 decoding.

        Args:
            s1_ids (torch.Tensor): Input tensor of s1 token IDs. Shape: [batch_size, seq_len]
            s2_ids (torch.Tensor): Input tensor of s2 token IDs. Shape: [batch_size, seq_len]
            stamp (torch.Tensor, optional): Temporal stamp tensor. Shape: [batch_size, seq_len]. Defaults to None.
            padding_mask (torch.Tensor, optional): Mask for padding tokens. Shape: [batch_size, seq_len]. Defaults to None.

        Returns:
            Tuple[torch.Tensor, torch.Tensor]:
                - s1 logits: Logits for s1 token predictions. Shape: [batch_size, seq_len, s1_vocab_size]
                - context: Context representation from the Transformer. Shape: [batch_size, seq_len, d_model]
        """
        x = self.embedding([s1_ids, s2_ids])
        if stamp is not None:
            time_embedding = self.time_emb(stamp)
            x = x + time_embedding
        x = self.token_drop(x)

        for layer in self.transformer:
            x = layer(x, key_padding_mask=padding_mask)

        x = self.norm(x)

        s1_logits = self.head(x)
        return s1_logits, x

    def decode_s2(self, context, s1_ids, padding_mask=None):
        """
        Decodes the s2 tokens, conditioned on the context and s1 tokens.

        This method decodes s2 tokens based on a pre-computed context representation (typically from `decode_s1`)
        and the s1 token IDs. It uses the dependency-aware layer and the conditional s2 head to predict s2 tokens.

        Args:
            context (torch.Tensor): Context representation from the transformer (output of decode_s1).
                                     Shape: [batch_size, seq_len, d_model]
            s1_ids (torch.Tensor): Input tensor of s1 token IDs. Shape: [batch_size, seq_len]
            padding_mask (torch.Tensor, optional): Mask for padding tokens. Shape: [batch_size, seq_len]. Defaults to None.

        Returns:
            torch.Tensor: s2 logits. Shape: [batch_size, seq_len, s2_vocab_size]
        """
        sibling_embed = self.embedding.emb_s1(s1_ids)
        x2 = self.dep_layer(context, sibling_embed, key_padding_mask=padding_mask)
        return self.head.cond_forward(x2)


def top_k_top_p_filtering(
        logits,
        top_k: int = 0,
        top_p: float = 1.0,
        filter_value: float = -float("Inf"),
        min_tokens_to_keep: int = 1,
):
    """Filter a distribution of logits using top-k and/or nucleus (top-p) filtering
    Args:
        logits: logits distribution shape (batch size, vocabulary size)
        if top_k > 0: keep only top k tokens with highest probability (top-k filtering).
        if top_p < 1.0: keep the top tokens with cumulative probability >= top_p (nucleus filtering).
            Nucleus filtering is described in Holtzman et al. (http://arxiv.org/abs/1904.09751)
        Make sure we keep at least min_tokens_to_keep per batch example in the output
    From: https://gist.github.com/thomwolf/1a5a29f6962089e871b94cbd09daf317
    """
    if top_k > 0:
        top_k = min(max(top_k, min_tokens_to_keep), logits.size(-1))  # Safety check
        # Remove all tokens with a probability less than the last token of the top-k
        indices_to_remove = logits < torch.topk(logits, top_k)[0][..., -1, None]
        logits[indices_to_remove] = filter_value
        return logits

    if top_p < 1.0:
        sorted_logits, sorted_indices = torch.sort(logits, descending=True)
        cumulative_probs = torch.cumsum(F.softmax(sorted_logits, dim=-1), dim=-1)

        # Remove tokens with cumulative probability above the threshold (token with 0 are kept)
        sorted_indices_to_remove = cumulative_probs > top_p
        if min_tokens_to_keep > 1:
            # Keep at least min_tokens_to_keep (set to min_tokens_to_keep-1 because we add the first one below)
            sorted_indices_to_remove[..., :min_tokens_to_keep] = 0
        # Shift the indices to the right to keep also the first token above the threshold
        sorted_indices_to_remove[..., 1:] = sorted_indices_to_remove[..., :-1].clone()
        sorted_indices_to_remove[..., 0] = 0

        # scatter sorted tensors to original indexing
        indices_to_remove = sorted_indices_to_remove.scatter(1, sorted_indices, sorted_indices_to_remove)
        logits[indices_to_remove] = filter_value
        return logits


def sample_from_logits(logits, temperature=1.0, top_k=None, top_p=None, sample_logits=True):
    logits = logits / temperature
    if top_k is not None or top_p is not None:
        if top_k > 0 or top_p < 1.0:
            logits = top_k_top_p_filtering(logits, top_k=top_k, top_p=top_p)

    probs = F.softmax(logits, dim=-1)

    if not sample_logits:
        _, x = torch.topk(probs, k=1, dim=-1)
    else:
        x = torch.multinomial(probs, num_samples=1)

    return x


def auto_regressive_inference(tokenizer, model, x, x_stamp, y_stamp, max_context, pred_len, clip=5, T=1.0, top_k=0, top_p=0.99, sample_count=5, verbose=False):
    with torch.no_grad():
        x = torch.clip(x, -clip, clip)

        device = x.device
        x = x.unsqueeze(1).repeat(1, sample_count, 1, 1).reshape(-1, x.size(1), x.size(2)).to(device)
        x_stamp = x_stamp.unsqueeze(1).repeat(1, sample_count, 1, 1).reshape(-1, x_stamp.size(1), x_stamp.size(2)).to(device)
        y_stamp = y_stamp.unsqueeze(1).repeat(1, sample_count, 1, 1).reshape(-1, y_stamp.size(1), y_stamp.size(2)).to(device)

        x_token = tokenizer.encode(x, half=True)
        
        initial_seq_len = x.size(1)
        batch_size = x_token[0].size(0)
        total_seq_len = initial_seq_len + pred_len
        full_stamp = torch.cat([x_stamp, y_stamp], dim=1)

        generated_pre = x_token[0].new_empty(batch_size, pred_len)
        generated_post = x_token[1].new_empty(batch_size, pred_len)

        pre_buffer = x_token[0].new_zeros(batch_size, max_context)
        post_buffer = x_token[1].new_zeros(batch_size, max_context)
        buffer_len = min(initial_seq_len, max_context)
        if buffer_len > 0:
            start_idx = max(0, initial_seq_len - max_context)
            pre_buffer[:, :buffer_len] = x_token[0][:, start_idx:start_idx + buffer_len]
            post_buffer[:, :buffer_len] = x_token[1][:, start_idx:start_idx + buffer_len]

        if verbose:
            ran = trange
        else:
            ran = range
        for i in ran(pred_len):
            current_seq_len = initial_seq_len + i
            window_len = min(current_seq_len, max_context)

            if current_seq_len <= max_context:
                input_tokens = [
                    pre_buffer[:, :window_len],
                    post_buffer[:, :window_len]
                ]
            else:
                input_tokens = [pre_buffer, post_buffer]

            context_end = current_seq_len
            context_start = max(0, context_end - max_context)
            current_stamp = full_stamp[:, context_start:context_end, :].contiguous()

            s1_logits, context = model.decode_s1(input_tokens[0], input_tokens[1], current_stamp)
            s1_logits = s1_logits[:, -1, :]
            sample_pre = sample_from_logits(s1_logits, temperature=T, top_k=top_k, top_p=top_p, sample_logits=True)

            s2_logits = model.decode_s2(context, sample_pre)
            s2_logits = s2_logits[:, -1, :]
            sample_post = sample_from_logits(s2_logits, temperature=T, top_k=top_k, top_p=top_p, sample_logits=True)

            generated_pre[:, i] = sample_pre.squeeze(-1)
            generated_post[:, i] = sample_post.squeeze(-1)

            if current_seq_len < max_context:
                pre_buffer[:, current_seq_len] = sample_pre.squeeze(-1)
                post_buffer[:, current_seq_len] = sample_post.squeeze(-1)
            else:
                pre_buffer.copy_(torch.roll(pre_buffer, shifts=-1, dims=1))
                post_buffer.copy_(torch.roll(post_buffer, shifts=-1, dims=1))
                pre_buffer[:, -1] = sample_pre.squeeze(-1)
                post_buffer[:, -1] = sample_post.squeeze(-1)

        full_pre = torch.cat([x_token[0], generated_pre], dim=1)
        full_post = torch.cat([x_token[1], generated_post], dim=1)

        context_start = max(0, total_seq_len - max_context)
        input_tokens = [
            full_pre[:, context_start:total_seq_len].contiguous(),
            full_post[:, context_start:total_seq_len].contiguous()
        ]
        z = tokenizer.decode(input_tokens, half=True)
        z = z.reshape(-1, sample_count, z.size(1), z.size(2))
        preds = z.cpu().numpy()
        preds = np.mean(preds, axis=1)

        return preds


def calc_time_stamps(x_timestamp):
    time_df = pd.DataFrame()
    time_df['minute'] = x_timestamp.dt.minute
    time_df['hour'] = x_timestamp.dt.hour
    time_df['weekday'] = x_timestamp.dt.weekday
    time_df['day'] = x_timestamp.dt.day
    time_df['month'] = x_timestamp.dt.month
    return time_df


class KronosPredictor:

    def __init__(self, model, tokenizer, device=None, max_context=512, clip=5):
        self.tokenizer = tokenizer
        self.model = model
        self.max_context = max_context
        self.clip = clip
        self.price_cols = ['open', 'high', 'low', 'close']
        self.vol_col = 'volume'
        self.amt_vol = 'amount'
        self.time_cols = ['minute', 'hour', 'weekday', 'day', 'month']
        
        # Auto-detect device if not specified
        if device is None:
            if torch.cuda.is_available():
                device = "cuda:0"
            elif hasattr(torch.backends, 'mps') and torch.backends.mps.is_available():
                device = "mps"
            else:
                device = "cpu"
        
        self.device = device

        self.tokenizer = self.tokenizer.to(self.device)
        self.model = self.model.to(self.device)

    def generate(self, x, x_stamp, y_stamp, pred_len, T, top_k, top_p, sample_count, verbose):

        x_tensor = torch.from_numpy(np.array(x).astype(np.float32)).to(self.device)
        x_stamp_tensor = torch.from_numpy(np.array(x_stamp).astype(np.float32)).to(self.device)
        y_stamp_tensor = torch.from_numpy(np.array(y_stamp).astype(np.float32)).to(self.device)

        preds = auto_regressive_inference(self.tokenizer, self.model, x_tensor, x_stamp_tensor, y_stamp_tensor, self.max_context, pred_len,
                                          self.clip, T, top_k, top_p, sample_count, verbose)
        preds = preds[:, -pred_len:, :]
        return preds

    def predict(self, df, x_timestamp, y_timestamp, pred_len, T=1.0, top_k=0, top_p=0.9, sample_count=1, verbose=True):

        if not isinstance(df, pd.DataFrame):
            raise ValueError("Input must be a pandas DataFrame.")

        if not all(col in df.columns for col in self.price_cols):
            raise ValueError(f"Price columns {self.price_cols} not found in DataFrame.")

        df = df.copy()
        if self.vol_col not in df.columns:
            df[self.vol_col] = 0.0  # Fill missing volume with zeros
            df[self.amt_vol] = 0.0  # Fill missing amount with zeros
        if self.amt_vol not in df.columns and self.vol_col in df.columns:
            df[self.amt_vol] = df[self.vol_col] * df[self.price_cols].mean(axis=1)

        if df[self.price_cols + [self.vol_col, self.amt_vol]].isnull().values.any():
            raise ValueError("Input DataFrame contains NaN values in price or volume columns.")

        x_time_df = calc_time_stamps(x_timestamp)
        y_time_df = calc_time_stamps(y_timestamp)

        x = df[self.price_cols + [self.vol_col, self.amt_vol]].values.astype(np.float32)
        x_stamp = x_time_df.values.astype(np.float32)
        y_stamp = y_time_df.values.astype(np.float32)

        x_mean, x_std = np.mean(x, axis=0), np.std(x, axis=0)

        x = (x - x_mean) / (x_std + 1e-5)
        x = np.clip(x, -self.clip, self.clip)

        x = x[np.newaxis, :]
        x_stamp = x_stamp[np.newaxis, :]
        y_stamp = y_stamp[np.newaxis, :]

        preds = self.generate(x, x_stamp, y_stamp, pred_len, T, top_k, top_p, sample_count, verbose)

        preds = preds.squeeze(0)
        preds = preds * (x_std + 1e-5) + x_mean

        pred_df = pd.DataFrame(preds, columns=self.price_cols + [self.vol_col, self.amt_vol], index=y_timestamp)
        return pred_df


    def predict_batch(self, df_list, x_timestamp_list, y_timestamp_list, pred_len, T=1.0, top_k=0, top_p=0.9, sample_count=1, verbose=True):
        """
        Perform parallel (batch) prediction on multiple time series. All series must have the same historical length and prediction length (pred_len).

        Args:
            df_list (List[pd.DataFrame]): List of input DataFrames, each containing price columns and optional volume/amount columns.
            x_timestamp_list (List[pd.DatetimeIndex or Series]): List of timestamps corresponding to historical data, length should match the number of rows in each DataFrame.
            y_timestamp_list (List[pd.DatetimeIndex or Series]): List of future prediction timestamps, length should equal pred_len.
            pred_len (int): Number of prediction steps.
            T (float): Sampling temperature.
            top_k (int): Top-k filtering threshold.
            top_p (float): Top-p (nucleus sampling) threshold.
            sample_count (int): Number of parallel samples per series, automatically averaged internally.
            verbose (bool): Whether to display autoregressive progress.

        Returns:
            List[pd.DataFrame]: List of prediction results in the same order as input, each DataFrame contains
                                `open, high, low, close, volume, amount` columns, indexed by corresponding `y_timestamp`.
        """
        # Basic validation
        if not isinstance(df_list, (list, tuple)) or not isinstance(x_timestamp_list, (list, tuple)) or not isinstance(y_timestamp_list, (list, tuple)):
            raise ValueError("df_list, x_timestamp_list, y_timestamp_list must be list or tuple types.")
        if not (len(df_list) == len(x_timestamp_list) == len(y_timestamp_list)):
            raise ValueError("df_list, x_timestamp_list, y_timestamp_list must have consistent lengths.")

        num_series = len(df_list)

        x_list = []
        x_stamp_list = []
        y_stamp_list = []
        means = []
        stds = []
        seq_lens = []
        y_lens = []

        for i in range(num_series):
            df = df_list[i]
            if not isinstance(df, pd.DataFrame):
                raise ValueError(f"Input at index {i} is not a pandas DataFrame.")
            if not all(col in df.columns for col in self.price_cols):
                raise ValueError(f"DataFrame at index {i} is missing price columns {self.price_cols}.")

            df = df.copy()
            if self.vol_col not in df.columns:
                df[self.vol_col] = 0.0
                df[self.amt_vol] = 0.0
            if self.amt_vol not in df.columns and self.vol_col in df.columns:
                df[self.amt_vol] = df[self.vol_col] * df[self.price_cols].mean(axis=1)

            if df[self.price_cols + [self.vol_col, self.amt_vol]].isnull().values.any():
                raise ValueError(f"DataFrame at index {i} contains NaN values in price or volume columns.")

            x_timestamp = x_timestamp_list[i]
            y_timestamp = y_timestamp_list[i]

            x_time_df = calc_time_stamps(x_timestamp)
            y_time_df = calc_time_stamps(y_timestamp)

            x = df[self.price_cols + [self.vol_col, self.amt_vol]].values.astype(np.float32)
            x_stamp = x_time_df.values.astype(np.float32)
            y_stamp = y_time_df.values.astype(np.float32)

            if x.shape[0] != x_stamp.shape[0]:
                raise ValueError(f"Inconsistent lengths at index {i}: x has {x.shape[0]} vs x_stamp has {x_stamp.shape[0]}.")
            if y_stamp.shape[0] != pred_len:
                raise ValueError(f"y_timestamp length at index {i} should equal pred_len={pred_len}, got {y_stamp.shape[0]}.")

            x_mean, x_std = np.mean(x, axis=0), np.std(x, axis=0)
            x_norm = (x - x_mean) / (x_std + 1e-5)
            x_norm = np.clip(x_norm, -self.clip, self.clip)

            x_list.append(x_norm)
            x_stamp_list.append(x_stamp)
            y_stamp_list.append(y_stamp)
            means.append(x_mean)
            stds.append(x_std)

            seq_lens.append(x_norm.shape[0])
            y_lens.append(y_stamp.shape[0])

        # Require all series to have consistent historical and prediction lengths for batch processing
        if len(set(seq_lens)) != 1:
            raise ValueError(f"Parallel prediction requires all series to have consistent historical lengths, got: {seq_lens}")
        if len(set(y_lens)) != 1:
            raise ValueError(f"Parallel prediction requires all series to have consistent prediction lengths, got: {y_lens}")

        x_batch = np.stack(x_list, axis=0).astype(np.float32)           # (B, seq_len, feat)
        x_stamp_batch = np.stack(x_stamp_list, axis=0).astype(np.float32) # (B, seq_len, time_feat)
        y_stamp_batch = np.stack(y_stamp_list, axis=0).astype(np.float32) # (B, pred_len, time_feat)

        preds = self.generate(x_batch, x_stamp_batch, y_stamp_batch, pred_len, T, top_k, top_p, sample_count, verbose)
        # preds: (B, pred_len, feat)

        pred_dfs = []
        for i in range(num_series):
            preds_i = preds[i] * (stds[i] + 1e-5) + means[i]
            pred_df = pd.DataFrame(preds_i, columns=self.price_cols + [self.vol_col, self.amt_vol], index=y_timestamp_list[i])
            pred_dfs.append(pred_df)

        return pred_dfs




================================================================================
FILE: model\module.py
SIZE: 23426
SHA256: A07EDBADC0E96804C8158C021BBC6063BB7CC43B34D7FC470D5C8FF2005A409F
================================================================================
import math

from einops import rearrange, reduce
import torch
import torch.nn as nn
from torch.autograd import Function
import torch.nn.functional as F


class DifferentiableEntropyFunction(Function):
    @staticmethod
    def forward(ctx, zq, basis, K, eps):
        zb = (zq + 1) / 2
        zi = ((zb * basis).sum(-1)).to(torch.int64)
        cnt = torch.scatter_reduce(torch.zeros(2 ** K, device=zq.device, dtype=zq.dtype),
                                   0,
                                   zi.flatten(),
                                   torch.ones_like(zi.flatten()).to(zq.dtype),
                                   'sum')
        prob = (cnt + eps) / (cnt + eps).sum()
        H = -(prob * torch.log(prob)).sum()
        ctx.save_for_backward(zq, zi, prob)
        ctx.K = K
        return H

    @staticmethod
    def backward(ctx, grad_output):
        zq, zi, prob = ctx.saved_tensors
        grad_array = -grad_output * (torch.log(prob) + 1) / zi.numel() / ctx.K
        reord_grad = grad_array[zi.flatten()].reshape(zi.shape)
        grad_input = reord_grad.unsqueeze(-1) * zq
        return grad_input, None, None, None, None


def codebook_entropy(zq, basis, K, eps=1e-4):
    return DifferentiableEntropyFunction.apply(zq, basis, K, eps)


class BinarySphericalQuantizer(nn.Module):
    def __init__(self, embed_dim, beta, gamma0, gamma, zeta,
                 input_format='bchw',
                 soft_entropy=True, group_size=9,
                 persample_entropy_compute='analytical',
                 cb_entropy_compute='group',
                 l2_norm=True,
                 inv_temperature=1):
        """
        Paper link: https://arxiv.org/pdf/2406.07548.pdf
        Here we use the official implementation of the BinarySphericalQuantizer.
        """
        super().__init__()
        self.embed_dim = embed_dim
        self.beta = beta  # loss weight for commit loss
        self.gamma0 = gamma0  # loss weight for entropy penalty
        self.gamma = gamma  # loss weight for entropy penalty
        self.zeta = zeta  # loss weight for entire entropy penalty
        self.input_format = input_format
        assert self.embed_dim % group_size == 0, "embed_dim must be divisible by group_size"
        self.num_groups = self.embed_dim // group_size
        self.group_size = group_size
        assert persample_entropy_compute in ['group', 'analytical'], "persample_entropy_compute must be either 'group' or 'analytical'"
        assert cb_entropy_compute in ['group', 'nce'], "cb_entropy_compute must be either 'group' or 'nce'"
        self.persample_entropy_compute = persample_entropy_compute
        self.cb_entropy_compute = cb_entropy_compute
        self.l2_norm = l2_norm
        self.inv_temperature = inv_temperature

        self.register_buffer('basis', 2 ** torch.arange(embed_dim - 1, -1, -1))
        self.register_buffer('group_basis', 2 ** torch.arange(group_size - 1, -1, -1))

        self.num_dimensions = 2 ** embed_dim
        self.bits_per_index = embed_dim

        # we only need to keep the codebook portion up to the group size
        # because we approximate the H loss with this subcode
        group_codes = torch.arange(2 ** self.group_size)
        group_codebook = self.indexes_to_codes(group_codes).float()[:, -group_size:]
        self.register_buffer('group_codebook', group_codebook, persistent=False)

        self.soft_entropy = soft_entropy  # soft_entropy: Sec 3.2 of https://arxiv.org/pdf/1911.05894.pdf

    def quantize(self, z):
        assert z.shape[-1] == self.embed_dim, f"Expected {self.embed_dim} dimensions, got {z.shape[-1]}"

        zhat = torch.where(z > 0,
                           torch.tensor(1, dtype=z.dtype, device=z.device),
                           torch.tensor(-1, dtype=z.dtype, device=z.device))
        return z + (zhat - z).detach()

    def forward(self, z, collect_metrics=True):
        # if self.input_format == 'bchw':
        #     z = rearrange(z, 'b c h w -> b h w c')
        zq = self.quantize(z)

        q_scale = 1. / (self.embed_dim ** 0.5) if self.l2_norm else 1.

        zq = zq * q_scale

        if not collect_metrics:
            return zq, zq.new_zeros(()), {}

        indices = self.codes_to_indexes(zq.detach())
        group_indices = self.codes_to_group_indexes(zq.detach())
        if not self.training:
            used_codes = torch.unique(indices, return_counts=False)
        else:
            used_codes = None

        if self.soft_entropy:
            persample_entropy, cb_entropy, avg_prob = self.soft_entropy_loss(z)
            entropy_penalty = self.gamma0 * persample_entropy - self.gamma * cb_entropy
        else:
            zb_by_sample = ((zq + 1) / 2).reshape(z.shape[0], -1, z.shape[-1]).to(torch.float32)
            persample_entropy = self.get_hard_per_sample_entropy(zb_by_sample)
            cb_entropy = codebook_entropy(zq, self.basis, self.embed_dim)
            entropy_penalty = self.gamma0 * persample_entropy - self.gamma * cb_entropy

        # commit loss
        commit_loss = self.beta * torch.mean(((zq.detach() - z) ** 2).sum(dim=-1))

        # if self.input_format == 'bchw':
        #     zq = rearrange(zq, 'b h w c -> b c h w')

        return (
            zq,
            commit_loss + self.zeta * entropy_penalty / self.inv_temperature,
            {"H": cb_entropy, "used_codes": used_codes, "indices": indices, "group_indices": group_indices,
             "avg_prob": avg_prob}
        )

    def soft_entropy_loss(self, z):
        # if we divide the code in subgroups of size group_size, the codebook will be of size 2 ** group_size
        # the sub-code is the last group_size bits of the full code
        group_code_book = self.group_codebook / (self.embed_dim ** 0.5 if self.l2_norm else 1)
        divided_z = rearrange(z, '... (g c) -> ... g c', c=self.group_size)

        # we calculate the distance between the divided_z and the codebook for each subgroup
        distance = - 2 * torch.einsum('... g c, d c ->... g d', divided_z, group_code_book)
        prob = (-distance * self.inv_temperature).softmax(dim=-1)
        if self.persample_entropy_compute == 'analytical':
            if self.l2_norm:
                p = torch.sigmoid(-4 * z / (self.embed_dim ** 0.5) * self.inv_temperature)
            else:
                p = torch.sigmoid(-4 * z * self.inv_temperature)
            prob = torch.stack([p, 1 - p], dim=-1)
            per_sample_entropy = self.get_entropy(prob, dim=-1, normalize=False).sum(dim=-1).mean()
        else:
            per_sample_entropy = self.get_entropy(prob, dim=-1, normalize=False).sum(dim=-1).mean()

        # macro average of the probability of each subgroup
        avg_prob = reduce(prob, '... g d ->g d', 'mean')
        codebook_entropy = self.get_entropy(avg_prob, dim=-1, normalize=False)

        # the approximation of the entropy is the sum of the entropy of each subgroup
        return per_sample_entropy, codebook_entropy.sum(), avg_prob

    def get_hard_per_sample_entropy(self, zb_by_sample):
        probs_per_dim = zb_by_sample.sum(1) / zb_by_sample.shape[1]
        persample_entropy = - probs_per_dim * torch.log(probs_per_dim + 1e-8) - (1 - probs_per_dim) * torch.log(1 - probs_per_dim + 1e-8)
        persample_entropy = persample_entropy.sum(-1)
        return persample_entropy.mean()

    def codes_to_indexes(self, zhat):
        """Converts a `code` to an index in the codebook.
        Args:
            zhat: A tensor of shape (B, ..., C) containing the codes. must be in {-1, 1}
        """
        assert zhat.shape[-1] == self.embed_dim, f"Expected {self.embed_dim} dimensions, got {zhat.shape[-1]}"
        return ((zhat + 1) / 2 * self.basis).sum(axis=-1).to(torch.int64)

    def codes_to_group_indexes(self, zhat):
        """Converts a `code` to a list of indexes (in groups) in the codebook.
        Args:
            zhat: A tensor of shape (B, ..., C) containing the codes. must be in {-1, 1}
        """
        zhat_in_group = rearrange(zhat, 'b ... (g c) -> b ... g c', c=self.group_size)
        return ((zhat_in_group + 1) / 2 * self.group_basis).sum(axis=-1).to(torch.int64)

    def indexes_to_codes(self, indices):
        """Inverse of `indexes_to_codes`."""
        indices = indices.unsqueeze(-1)
        codes_non_centered = torch.remainder(
            torch.floor_divide(indices, self.basis), 2
        )
        return codes_non_centered * 2 - 1

    def group_indexes_to_codes(self, group_indices):
        """Inverse of `group_indexes_to_codes`."""
        group_indices = group_indices.unsqueeze(-1)
        codes_non_centered = torch.remainder(
            torch.floor_divide(group_indices, self.group_basis), 2
        )
        codes_non_centered = rearrange(codes_non_centered, 'b ... g c -> b ... (g c)')
        return codes_non_centered * 2 - 1

    def get_entropy(self, count, dim=-1, eps=1e-4, normalize=True):
        if normalize:
            probs = (count + eps) / (count + eps).sum(dim=dim, keepdim=True)
        else:
            probs = count
        H = -(probs * torch.log(probs + 1e-8)).sum(dim=dim)
        return H

    def get_group_codebook_entry(self, group_indices):
        z_q = self.group_indexes_to_codes(group_indices)
        q_scale = 1. / (self.embed_dim ** 0.5) if self.l2_norm else 1.
        z_q = z_q * q_scale
        if self.input_format == 'bchw':
            h, w = int(z_q.shape[1] ** 0.5)
            assert h * w == z_q.shape[1], 'Invalid sequence length'
            z_q = rearrange(z_q, 'b (h w) c -> b c h w', h=h)
        return z_q

    def get_codebook_entry(self, indices):
        z_q = self.indexes_to_codes(indices)
        q_scale = 1. / (self.embed_dim ** 0.5) if self.l2_norm else 1.
        z_q = z_q * q_scale
        if self.input_format == 'bchw':
            h, w = int(z_q.shape[1] ** 0.5)
            assert h * w == z_q.shape[1], 'Invalid sequence length'
            z_q = rearrange(z_q, 'b (h w) c -> b c h w', h=h)
        return z_q


class BSQuantizer(nn.Module):

    def __init__(self, s1_bits, s2_bits, beta, gamma0, gamma, zeta, group_size):
        super().__init__()
        self.codebook_dim = s1_bits + s2_bits
        self.s1_bits = s1_bits
        self.s2_bits = s2_bits
        self.bsq = BinarySphericalQuantizer(self.codebook_dim, beta, gamma0, gamma, zeta, group_size=group_size)

    def bits_to_indices(self, bits):
        bits = (bits >= 0).to(torch.long)
        indices = 2 ** torch.arange(
            0,
            bits.shape[-1],
            1,
            dtype=torch.long,
            device=bits.device,
        )
        return (bits * indices).sum(-1)

    def forward(self, z, half=False, collect_metrics=True):
        z = F.normalize(z, dim=-1)
        quantized, bsq_loss, metrics = self.bsq(z, collect_metrics=collect_metrics)
        if half:
            q_pre = quantized[:, :, :self.s1_bits]
            q_post = quantized[:, :, self.s1_bits:]
            z_indices = [self.bits_to_indices(q_pre), self.bits_to_indices(q_post)]
        else:
            z_indices = self.bits_to_indices(quantized)
        return bsq_loss, quantized, z_indices


class RMSNorm(torch.nn.Module):
    def __init__(self, dim: int, eps: float = 1e-5):
        super().__init__()
        self.eps = eps
        self.weight = nn.Parameter(torch.ones(dim))

    def _norm(self, x):
        return x * torch.rsqrt(torch.mean(x * x, dim=-1, keepdim=True) + self.eps)

    def forward(self, x):
        output = self._norm(x.float()).type_as(x)
        return output * self.weight


class FeedForward(nn.Module):
    def __init__(self, d_model, ff_dim, ffn_dropout_p=0.0):
        super().__init__()

        self.w1 = nn.Linear(d_model, ff_dim, bias=False)
        self.w3 = nn.Linear(d_model, ff_dim, bias=False)
        self.w2 = nn.Linear(ff_dim, d_model, bias=False)
        self.ffn_dropout = nn.Dropout(ffn_dropout_p)

    def forward(self, x):
        return self.ffn_dropout(self.w2(F.silu(self.w1(x)) * self.w3(x)))


class RotaryPositionalEmbedding(nn.Module):
    def __init__(self, dim):
        super().__init__()
        inv_freq = 1.0 / (10000 ** (torch.arange(0, dim, 2).float() / dim))
        self.register_buffer("inv_freq", inv_freq)
        self.seq_len_cached = None
        self.cos_cached = None
        self.sin_cached = None

    def _update_cos_sin_cache(self, x, seq_len):
        if seq_len != self.seq_len_cached:
            self.seq_len_cached = seq_len
            t = torch.arange(seq_len, device=x.device).type_as(self.inv_freq)
            freqs = torch.einsum('i,j->ij', t, self.inv_freq)
            emb = torch.cat((freqs, freqs), dim=-1).to(x.device)
            self.cos_cached = emb.cos()[None, None, :, :]
            self.sin_cached = emb.sin()[None, None, :, :]
        return self.cos_cached, self.sin_cached

    def forward(self, q, k):
        cos, sin = self._update_cos_sin_cache(q, q.shape[-2])
        return (
            (q * cos) + (self._rotate_half(q) * sin),
            (k * cos) + (self._rotate_half(k) * sin),
        )

    def _rotate_half(self, x):
        x1, x2 = x.chunk(2, dim=-1)
        return torch.cat((-x2, x1), dim=-1)


class MultiHeadAttentionWithRoPE(nn.Module):
    def __init__(self, d_model, n_heads, attn_dropout_p=0.0, resid_dropout_p=0.0):
        super().__init__()
        self.d_model = d_model
        self.n_heads = n_heads
        self.head_dim = d_model // n_heads

        self.q_proj = nn.Linear(d_model, d_model)
        self.k_proj = nn.Linear(d_model, d_model)
        self.v_proj = nn.Linear(d_model, d_model)
        self.out_proj = nn.Linear(d_model, d_model)
        self.rotary = RotaryPositionalEmbedding(self.head_dim)
        self.attn_dropout_p = attn_dropout_p
        self.resid_dropout = nn.Dropout(resid_dropout_p)

    def forward(self, x, key_padding_mask=None):
        batch_size, seq_len, _ = x.shape

        q = self.q_proj(x).view(batch_size, seq_len, self.n_heads, self.head_dim).transpose(1, 2)
        k = self.k_proj(x).view(batch_size, seq_len, self.n_heads, self.head_dim).transpose(1, 2)
        v = self.v_proj(x).view(batch_size, seq_len, self.n_heads, self.head_dim).transpose(1, 2)

        q, k = self.rotary(q, k)

        if key_padding_mask is not None:
            attn_mask = key_padding_mask.unsqueeze(1).unsqueeze(2)  # [batch, 1, 1, seq_len]
            attn_mask = attn_mask.expand(-1, self.n_heads, seq_len, -1)  # [batch, n_heads, q_len, k_len]
        else:
            attn_mask = None

        attn_output = F.scaled_dot_product_attention(
            q, k, v,
            attn_mask=attn_mask,
            dropout_p=self.attn_dropout_p if self.training else 0.0,
            is_causal=True
        )

        attn_output = attn_output.transpose(1, 2).contiguous().view(batch_size, seq_len, self.d_model)
        return self.resid_dropout(self.out_proj(attn_output))


class MultiHeadCrossAttentionWithRoPE(nn.Module):
    def __init__(self, d_model, n_heads, attn_dropout_p=0.0, resid_dropout=0.0):
        super().__init__()
        self.d_model = d_model
        self.n_heads = n_heads
        self.head_dim = d_model // n_heads

        self.q_proj = nn.Linear(d_model, d_model)
        self.k_proj = nn.Linear(d_model, d_model)
        self.v_proj = nn.Linear(d_model, d_model)
        self.out_proj = nn.Linear(d_model, d_model)
        self.rotary = RotaryPositionalEmbedding(self.head_dim)
        self.attn_dropout_p = attn_dropout_p
        self.resid_dropout = nn.Dropout(resid_dropout)

    def forward(self, query, key, value, key_padding_mask=None):
        batch_size, q_len, _ = query.shape
        _, seq_len, _ = key.shape

        q = self.q_proj(query).view(batch_size, q_len, self.n_heads, self.head_dim).transpose(1, 2)
        k = self.k_proj(key).view(batch_size, seq_len, self.n_heads, self.head_dim).transpose(1, 2)
        v = self.v_proj(value).view(batch_size, seq_len, self.n_heads, self.head_dim).transpose(1, 2)

        q, k = self.rotary(q, k)

        if key_padding_mask is not None:
            attn_mask = key_padding_mask.unsqueeze(1).unsqueeze(2)
            attn_mask = attn_mask.expand(-1, self.n_heads, q_len, -1)
        else:
            attn_mask = None

        is_causal_flag = self.training

        attn_output = F.scaled_dot_product_attention(
            q, k, v,
            attn_mask=attn_mask,
            dropout_p=self.attn_dropout_p if self.training else 0.0,
            is_causal=is_causal_flag
        )

        attn_output = attn_output.transpose(1, 2).contiguous().view(batch_size, q_len, self.d_model)
        return self.resid_dropout(self.out_proj(attn_output))


class HierarchicalEmbedding(nn.Module):
    def __init__(self, s1_bits, s2_bits, d_model=256):
        super().__init__()
        self.s1_bits = s1_bits
        self.s2_bits = s2_bits

        vocab_s1 = 2 ** s1_bits
        vocab_s2 = 2 ** s2_bits

        self.emb_s1 = nn.Embedding(vocab_s1, d_model)
        self.emb_s2 = nn.Embedding(vocab_s2, d_model)
        self.d_model = d_model
        self.fusion_proj = nn.Linear(d_model * 2, d_model)

        nn.init.normal_(self.emb_s1.weight, mean=0, std=d_model ** -0.5)
        nn.init.normal_(self.emb_s2.weight, mean=0, std=d_model ** -0.5)

    def split_token(self, token_ids: torch.Tensor, s2_bits: int):
        """Inputs:
            token_ids (torch.Tensor): Composite token IDs of shape [batch_size, seq_len] or [N], each in range [0, 2^(s1_bits + s2_bits) - 1].
            s2_bits (int): Number of low bits used for the fine token (s2).
        """
        assert isinstance(s2_bits, int) and s2_bits > 0, "s2_bits must be a positive integer"

        t = token_ids.long()
        mask = (1 << s2_bits) - 1
        s2_ids = t & mask           # extract low bits
        s1_ids = t >> s2_bits       # extract high bits
        return s1_ids, s2_ids

    def forward(self, token_ids):
        """Inputs:
        token_ids:
            - tuple or list: (s1_ids, s2_ids), each of shape [batch_size, seq_len], or
            - torch.Tensor: composite token IDs of shape [batch_size, seq_len], which will be split into (s1_ids, s2_ids) internally.
        Output: [batch_size, seq_len, d_model]
        """
        if isinstance(token_ids, tuple) or isinstance(token_ids, list):
            s1_ids, s2_ids = token_ids
        else:
            s1_ids, s2_ids = self.split_token(token_ids, self.s2_bits)
        s1_emb = self.emb_s1(s1_ids) * math.sqrt(self.d_model)
        s2_emb = self.emb_s2(s2_ids) * math.sqrt(self.d_model)
        return self.fusion_proj(torch.cat([s1_emb, s2_emb], dim=-1))


class DependencyAwareLayer(nn.Module):
    def __init__(self, d_model, n_heads=4, attn_dropout_p=0.0, resid_dropout=0.0):
        super().__init__()
        self.cross_attn = MultiHeadCrossAttentionWithRoPE(d_model, n_heads, attn_dropout_p, resid_dropout)
        self.norm = RMSNorm(d_model)

    def forward(self, hidden_states, sibling_embed, key_padding_mask=None):
        """hidden_states: [batch, seq_len, d_model]
        sibling_embed: Embedding from another subtoken
        """
        attn_out = self.cross_attn(
            query=sibling_embed,
            key=hidden_states,
            value=hidden_states,
            key_padding_mask=key_padding_mask
        )
        return self.norm(hidden_states + attn_out)


class TransformerBlock(nn.Module):
    def __init__(self, d_model, n_heads, ff_dim=1024, ffn_dropout_p=0.0, attn_dropout_p=0.0, resid_dropout_p=0.0):
        super().__init__()
        self.norm1 = RMSNorm(d_model)
        self.self_attn = MultiHeadAttentionWithRoPE(d_model, n_heads, attn_dropout_p, resid_dropout_p)
        self.norm2 = RMSNorm(d_model)
        self.ffn = FeedForward(d_model, ff_dim, ffn_dropout_p)

    def forward(self, x, key_padding_mask=None):
        residual = x
        x = self.norm1(x)
        attn_out = self.self_attn(x, key_padding_mask=key_padding_mask)
        x = residual + attn_out

        residual = x
        x = self.norm2(x)
        ffn_out = self.ffn(x)
        x = residual + ffn_out
        return x


class DualHead(nn.Module):
    def __init__(self, s1_bits, s2_bits, d_model):
        super().__init__()
        self.vocab_s1 = 2 ** s1_bits
        self.vocab_s2 = 2 ** s2_bits
        self.proj_s1 = nn.Linear(d_model, self.vocab_s1)
        self.proj_s2 = nn.Linear(d_model, self.vocab_s2)

    def compute_loss(self, s1_logits, s2_logits, s1_targets, s2_targets, padding_mask=None):
        if padding_mask is not None:
            valid_mask = (padding_mask == 0)
            s1_logits = s1_logits[valid_mask]
            s2_logits = s2_logits[valid_mask]
            s1_targets = s1_targets[valid_mask]
            s2_targets = s2_targets[valid_mask]
            ce_s1 = F.cross_entropy(s1_logits, s1_targets)
            ce_s2 = F.cross_entropy(s2_logits, s2_targets)
        else:
            ce_s1 = F.cross_entropy(s1_logits.reshape(-1, self.vocab_s1), s1_targets.reshape(-1))
            ce_s2 = F.cross_entropy(s2_logits.reshape(-1, self.vocab_s2), s2_targets.reshape(-1))
        ce_loss = (ce_s1 + ce_s2) / 2
        return ce_loss, ce_s1, ce_s2

    def forward(self, x):
        return self.proj_s1(x)

    def cond_forward(self, x2):
        return self.proj_s2(x2)


class FixedEmbedding(nn.Module):
    def __init__(self, c_in, d_model):
        super(FixedEmbedding, self).__init__()

        w = torch.zeros(c_in, d_model).float()
        w.require_grad = False

        position = torch.arange(0, c_in).float().unsqueeze(1)
        div_term = (torch.arange(0, d_model, 2).float() * -(math.log(10000.0) / d_model)).exp()

        w[:, 0::2] = torch.sin(position * div_term)
        w[:, 1::2] = torch.cos(position * div_term)

        self.emb = nn.Embedding(c_in, d_model)
        self.emb.weight = nn.Parameter(w, requires_grad=False)

    def forward(self, x):
        return self.emb(x).detach()


class TemporalEmbedding(nn.Module):
    def __init__(self, d_model, learn_pe):
        super(TemporalEmbedding, self).__init__()

        minute_size = 60
        hour_size = 24
        weekday_size = 7
        day_size = 32
        month_size = 13

        Embed = FixedEmbedding if not learn_pe else nn.Embedding
        self.minute_embed = Embed(minute_size, d_model)
        self.hour_embed = Embed(hour_size, d_model)
        self.weekday_embed = Embed(weekday_size, d_model)
        self.day_embed = Embed(day_size, d_model)
        self.month_embed = Embed(month_size, d_model)

    def forward(self, x):
        x = x.long()

        minute_x = self.minute_embed(x[:, :, 0])
        hour_x = self.hour_embed(x[:, :, 1])
        weekday_x = self.weekday_embed(x[:, :, 2])
        day_x = self.day_embed(x[:, :, 3])
        month_x = self.month_embed(x[:, :, 4])

        return hour_x + weekday_x + day_x + month_x + minute_x











================================================================================
FILE: model-server.py
SIZE: 20843
SHA256: 3E3ACC662E1F6754F6245AF9B64EC80096F6DDFB3071196D21AF634E1CEDCF24
================================================================================
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
model-server.py — سرویس محلی مدل‌های CandlePredictor (.pkl)

اجرا از ریشه پروژه:
  python model-server.py

پورت پیش‌فرض: 8790
مسیر مدل‌ها: analysis/models/candle_predictor_{tf}.pkl

models.zip را خودتان کامل extract کنید — کوتاه نکنید.
"""

from __future__ import annotations
import json
import traceback
from http.server import BaseHTTPRequestHandler, HTTPServer
from pathlib import Path
from urllib.parse import urlparse

ROOT = Path(__file__).resolve().parent
MODEL_DIR = ROOT / "analysis" / "models"
ALT_DIR = ROOT / "models"
TFS = ["1m", "3m", "5m", "15m", "30m", "1h", "4h", "1d"]
PORT = 8790

_cache = {}  # tf -> loaded predictor or raw object


def find_model_path(tf: str) -> Path | None:
    names = [
        f"rf_{tf}.pkl",
        f"candle_predictor_{tf}.pkl",
        f"candle_predictor_{tf.upper()}.pkl",
        f"{tf}.pkl",
        f"model_{tf}.pkl",
    ]
    for d in (MODEL_DIR, ALT_DIR, ROOT / "analysis" / "models"):
        for name in names:
            p = d / name
            if p.exists():
                return p
    # recursive shallow search
    for d in (MODEL_DIR, ALT_DIR):
        if not d.exists():
            continue
        for p in d.rglob(f"*candle*{tf}*.pkl"):
            return p
        for p in d.rglob(f"*{tf}*.pkl"):
            return p
    return None


def list_models() -> dict:
    out = {}
    for tf in TFS:
        p = find_model_path(tf)
        lg = MODEL_DIR / f"logit_{tf}.json"
        if not lg.exists():
            lg = ALT_DIR / f"logit_{tf}.json"
        out[tf] = {
            "exists": p is not None or lg.exists(),
            "path": str(p) if p else (str(lg) if lg.exists() else None),
            "type": "pkl" if p else ("logit" if lg.exists() else None),
        }
    return out


def load_model(tf: str):
    if tf in _cache:
        return _cache[tf]
    path = find_model_path(tf)
    if not path:
        raise FileNotFoundError(f"model not found for {tf} under analysis/models/")
    try:
        import joblib
        obj = joblib.load(path)
    except Exception:
        import pickle
        with open(path, "rb") as f:
            obj = pickle.load(f)
    _cache[tf] = obj
    return obj




def load_logit(tf: str):
    """مدل logit JSON محلی وقتی pkl نیست"""
    for d in (MODEL_DIR, ALT_DIR):
        p = d / f"logit_{tf}.json"
        if p.exists():
            with open(p, "r", encoding="utf-8") as f:
                return json.load(f)
    return None




def _ema(arr, period):
    if not arr:
        return []
    k = 2 / (period + 1)
    e = float(arr[0])
    out = [e]
    for x in arr[1:]:
        e = float(x) * k + e * (1 - k)
        out.append(e)
    return out


def _calc_rsi(closes, period=14):
    n = len(closes)
    out = [50.0] * n
    if n < period + 1:
        return out
    gains = losses = 0.0
    for i in range(1, period + 1):
        d = closes[i] - closes[i - 1]
        if d > 0:
            gains += d
        else:
            losses -= d
    avg_gain = gains / period
    avg_loss = losses / period
    out[period] = 100.0 if avg_loss == 0 else 100.0 - (100.0 / (1.0 + avg_gain / avg_loss))
    for i in range(period + 1, n):
        d = closes[i] - closes[i - 1]
        gain = d if d > 0 else 0.0
        loss = -d if d < 0 else 0.0
        avg_gain = (avg_gain * (period - 1) + gain) / period
        avg_loss = (avg_loss * (period - 1) + loss) / period
        out[i] = 100.0 if avg_loss == 0 else 100.0 - (100.0 / (1.0 + avg_gain / avg_loss))
    return out


def features_last_bar(candles):
    """همان ۱۹ ویژگی train_million.py برای آخرین کندل بسته‌شده."""
    if not candles or len(candles) < 55:
        return None
    closes = [float(c.get("close") or c.get("c") or 0) for c in candles]
    opens = [float(c.get("open") or c.get("o") or closes[i]) for i, c in enumerate(candles)]
    highs = [float(c.get("high") or c.get("h") or closes[i]) for i, c in enumerate(candles)]
    lows = [float(c.get("low") or c.get("l") or closes[i]) for i, c in enumerate(candles)]
    vols = [float(c.get("volume") or c.get("v") or 0) for c in candles]
    i = len(closes) - 1
    c = closes[i]
    if c <= 0 or i < 50:
        return None
    e9 = _ema(closes, 9)
    e50 = _ema(closes, 50)
    e200 = _ema(closes, 200)
    e12 = _ema(closes, 12)
    e26 = _ema(closes, 26)
    rsi_arr = _calc_rsi(closes, 14)
    macd_line = [e12[j] - e26[j] for j in range(len(closes))]
    macd_sig = _ema(macd_line, 9)
    macd_hist = [macd_line[j] - macd_sig[j] for j in range(len(closes))]
    bb_period = 20
    window = closes[i - bb_period + 1:i + 1]
    mean = sum(window) / bb_period
    variance = sum((x - mean) ** 2 for x in window) / bb_period
    bb_std = variance ** 0.5
    atr = 0.0
    for j in range(1, len(closes)):
        tr = max(highs[j] - lows[j], abs(highs[j] - closes[j - 1]), abs(lows[j] - closes[j - 1]))
        atr = tr if j == 1 else (atr * 13 + tr) / 14
    o, h, l = opens[i], highs[i], lows[i]
    r1 = (closes[i] - closes[i - 1]) / closes[i - 1]
    r3 = (closes[i] - closes[i - 3]) / closes[i - 3]
    r8 = (closes[i] - closes[i - 8]) / closes[i - 8]
    r20 = (closes[i] - closes[i - 20]) / closes[i - 20]
    hi = max(highs[j] for j in range(i - 10, i + 1))
    lo = min(lows[j] for j in range(i - 10, i + 1))
    rng = (hi - lo) / c
    v10 = sum(vols[i - 9:i + 1]) / 10
    v30 = sum(vols[i - 29:i + 1]) / 30
    vr = (v10 / v30) if v30 > 0 else 1.0
    body = (c - o) / c
    ema_spread = (e9[i] - e50[i]) / c
    ema200_dist = (c - e200[i]) / e200[i] if e200[i] > 0 else 0.0
    rsi = (rsi_arr[i] - 50.0) / 50.0
    macd_norm = macd_hist[i] / c
    macd_trend = 1.0 if macd_hist[i] > 0 else (-1.0 if macd_hist[i] < 0 else 0.0)
    bb_pos = (c - (mean - 2 * bb_std)) / (4 * bb_std + 1e-9) if bb_std > 0 else 0.5
    bb_width = (4 * bb_std) / mean if mean > 0 else 0.0
    atr_norm = atr / c if atr > 0 else 0.0
    upper_wick = (h - max(o, c)) / c
    lower_wick = (min(o, c) - l) / c
    body_ratio = abs(c - o) / (h - l + 1e-9)
    clv = ((c - l) - (h - c)) / (h - l + 1e-9)
    return [
        r1, r3, r8, r20, rng, vr, body,
        ema_spread, ema200_dist, rsi, macd_norm, macd_trend,
        bb_pos, bb_width, atr_norm, upper_wick, lower_wick,
        body_ratio, clv,
    ]


def predict_rf(tf: str, candles: list, horizon: int = 1) -> dict:
    """پیش‌بینی با RandomForest ذخیره‌شده از train_million."""
    obj = load_model(tf)
    if isinstance(obj, dict) and "model" in obj and "scaler" in obj:
        model, scaler = obj["model"], obj["scaler"]
    else:
        raise ValueError("rf payload missing model/scaler")
    feat = features_last_bar(candles)
    if not feat:
        raise ValueError("need >=55 candles for RF features")
    import numpy as np
    X = scaler.transform([feat])
    proba = None
    if hasattr(model, "predict_proba"):
        proba = model.predict_proba(X)[0]
        # class 1 = up
        classes = list(getattr(model, "classes_", [0, 1]))
        if 1 in classes:
            p_up = float(proba[classes.index(1)])
        else:
            p_up = float(proba[-1])
    else:
        pred = int(model.predict(X)[0])
        p_up = 0.65 if pred == 1 else 0.35
    direction = 1 if p_up >= 0.55 else (-1 if p_up <= 0.45 else 0)
    conf = int(min(88, max(40, abs(p_up - 0.5) * 200 + 42)))
    last = float(candles[-1].get("close") or candles[-1].get("c"))
    st = 900
    if len(candles) >= 2:
        t1 = int(candles[-1].get("time") or 0)
        t0 = int(candles[-2].get("time") or 0)
        if t1 and t0:
            st = max(60, t1 - t0)
    forecast = []
    px = last
    step = 0.0015 * direction
    for i in range(max(1, horizon)):
        o = px
        c = px * (1 + step * (0.9 ** i))
        forecast.append({
            "time": int(candles[-1].get("time") or 0) + (i + 1) * st,
            "open": o, "high": max(o, c), "low": min(o, c), "close": c,
        })
        px = c
    return {
        "ok": True,
        "source": "rf_pkl",
        "tf": tf,
        "dir": direction,
        "prob": p_up,
        "confidence": conf,
        "forecast": forecast,
    }


def predict_logit(tf: str, candles: list, horizon: int = 1) -> dict:
    model = load_logit(tf)
    if not model or not candles or len(candles) < 30:
        raise FileNotFoundError("logit model missing")
    closes = [float(c.get("close") or c.get("c") or 0) for c in candles]
    last = closes[-1]
    # ویژگی‌های ساده هم‌راستا با logit معمولی
    def ema(arr, n):
        k = 2 / (n + 1)
        e = arr[0]
        for x in arr[1:]:
            e = x * k + e * (1 - k)
        return e
    e7, e25, e99 = ema(closes[-80:], 7), ema(closes[-80:], 25), ema(closes[-120:] if len(closes)>99 else closes, min(99, len(closes)-1) or 1)
    mom = (closes[-1] - closes[-4]) / closes[-4] if closes[-4] else 0
    trend = 1 if e7 > e25 > e99 else (-1 if e7 < e25 < e99 else 0)
    # وزن‌ها از json اگر باشد
    w = model.get("w") or model.get("weights") or model.get("coef")
    bias = float(model.get("bias") or model.get("intercept") or 0)
    if isinstance(w, dict):
        z = bias + float(w.get("mom", 8)) * mom + float(w.get("trend", 0.4)) * trend
    elif isinstance(w, list) and len(w) >= 2:
        z = bias + float(w[0]) * mom + float(w[1]) * trend
    else:
        z = bias + 12 * mom + 0.45 * trend
    import math
    try:
        p = 1 / (1 + math.exp(-max(-20, min(20, z))))
    except Exception:
        p = 0.5
    direction = 1 if p >= 0.55 else (-1 if p <= 0.45 else 0)
    conf = int(min(72, max(35, abs(p - 0.5) * 200 + 40)))
    st = 900
    if len(candles) >= 2 and candles[-1].get("time") and candles[-2].get("time"):
        st = max(60, int(candles[-1]["time"] - candles[-2]["time"]))
    forecast = []
    px = last
    step = 0.0012 * direction
    for i in range(max(1, horizon)):
        o = px
        c = px * (1 + step * (0.85 ** i))
        forecast.append({
            "time": int(candles[-1].get("time") or 0) + (i + 1) * st,
            "open": o, "high": max(o, c), "low": min(o, c), "close": c
        })
        px = c
    return {
        "ok": True,
        "source": "logit_json",
        "tf": tf,
        "dir": direction,
        "prob": p,
        "confidence": conf,
        "forecast": forecast,
    }



def try_predict(tf: str, candles: list, horizon: int = 1) -> dict:
    # RF priority
    try:
        p = find_model_path(tf)
        if p and ("rf_" in p.name or True):
            obj = None
            try:
                obj = load_model(tf)
            except Exception:
                obj = None
            if isinstance(obj, dict) and "model" in obj and "scaler" in obj:
                return predict_rf(tf, candles, horizon)
    except Exception as _e:
        print("[model-server] rf skip", _e)
    """سعی در فراخوانی رابط‌های رایج CandlePredictor"""
    try:
        model = load_model(tf)
    except Exception:
        return predict_logit(tf, candles, horizon)
    if not candles:
        raise ValueError("no candles")

    # اگر شیء دارای متد predict / forecast / predict_next است
    for method in ("predict_next", "predict", "forecast", "predict_candles"):
        fn = getattr(model, method, None)
        if callable(fn):
            try:
                result = fn(candles, horizon=horizon)
            except TypeError:
                try:
                    result = fn(candles)
                except TypeError:
                    result = fn()
            return normalize_result(result, candles, horizon)

    # dict با کلید model / predictor
    if isinstance(model, dict):
        for k in ("predictor", "model", "pipe", "clf"):
            if k in model and hasattr(model[k], "predict"):
                return try_predict_wrapped(model[k], candles, horizon)

    # sklearn-like
    if hasattr(model, "predict"):
        return try_predict_wrapped(model, candles, horizon)

    return {
        "ok": True,
        "note": "model loaded but no known predict API — raw type=" + type(model).__name__,
        "tf": tf,
        "confidence": 40,
        "dir": 0,
        "forecast": [],
    }


def try_predict_wrapped(est, candles, horizon):
    import numpy as np
    closes = np.array([c["close"] for c in candles], dtype=float)
    # feature ساده: returns اخیر
    rets = np.diff(closes) / (closes[:-1] + 1e-12)
    feat = rets[-32:] if len(rets) >= 32 else np.pad(rets, (32 - len(rets), 0))
    X = feat.reshape(1, -1)
    try:
        pred = est.predict(X)
        val = float(np.ravel(pred)[0])
    except Exception as e:
        return {"ok": False, "error": "sklearn predict failed: " + str(e)}
    last = float(closes[-1])
    st = 900
    if len(candles) >= 2 and candles[-1].get("time") and candles[-2].get("time"):
        st = max(60, int(candles[-1]["time"] - candles[-2]["time"]))
    forecast = []
    px = last
    for i in range(max(1, horizon)):
        # val را به‌عنوان جهت/بازده تعبیر کن
        step = val if abs(val) < 0.05 else (0.002 if val > 0 else -0.002)
        o = px
        c = px * (1 + step)
        forecast.append({
            "time": int(candles[-1]["time"]) + (i + 1) * st,
            "open": o, "high": max(o, c), "low": min(o, c), "close": c
        })
        px = c
    return {
        "ok": True,
        "dir": 1 if val > 0 else -1 if val < 0 else 0,
        "confidence": min(90, 40 + abs(val) * 500),
        "forecast": forecast,
        "raw": val,
    }


def normalize_result(result, candles, horizon):
    if result is None:
        return {"ok": False, "error": "empty prediction"}
    if isinstance(result, dict):
        result = dict(result)
        result.setdefault("ok", True)
        return result
    # list of candles
    if isinstance(result, (list, tuple)):
        return {"ok": True, "forecast": list(result), "confidence": 50}
    return {"ok": True, "raw": str(result)[:200], "confidence": 40}


class Handler(BaseHTTPRequestHandler):
    def _cors(self):
        self.send_header("Access-Control-Allow-Origin", "*")
        self.send_header("Access-Control-Allow-Methods", "GET, POST, OPTIONS")
        self.send_header("Access-Control-Allow-Headers", "Content-Type")

    def do_OPTIONS(self):
        self.send_response(204)
        self._cors()
        self.end_headers()

    def do_GET(self):
        path = urlparse(self.path).path
        if path in ('/health', '/'):
            self.send_response(200)
            self._cors()
            self.send_header('Content-Type', 'application/json')
            self.end_headers()
            self.wfile.write(json.dumps({'ok': True, 'service': 'model-server', 'models': list_models()}).encode())
            return
        if path in ("/", "/status"):
            models = list_models()
            body = {
                "ok": True,
                "models": {tf: models[tf]["exists"] for tf in TFS},
                "paths": models,
                "model_dir": str(MODEL_DIR),
                "hint": "Place full models.zip extract under analysis/models/",
            }
            return self._json(200, body)
        self._json(404, {"ok": False, "error": "not found"})

    def do_POST(self):
        path = urlparse(self.path).path
        length = int(self.headers.get("Content-Length") or 0)
        raw = self.rfile.read(length) if length else b"{}"
        try:
            data = json.loads(raw.decode("utf-8") or "{}")
        except Exception:
            return self._json(400, {"ok": False, "error": "bad json"})

        if path == "/predict":
            tf = data.get("tf") or "15m"
            candles = data.get("candles") or []
            horizon = int(data.get("horizon") or 1)
            try:
                out = try_predict(tf, candles, horizon)
                out["tf"] = tf
                out["source"] = "model"
                return self._json(200, out)
            except FileNotFoundError as e:
                return self._json(404, {"ok": False, "error": str(e)})
            except Exception as e:
                return self._json(500, {
                    "ok": False,
                    "error": str(e),
                    "trace": traceback.format_exc()[-800:],
                })
        if path == "/analyze":
            ctx = data.get("context") or {}
            task = data.get("task") or "weekly_analysis"
            if ctx.get("ping"):
                return self._json(200, {"ok": True, "source": "model-server-analyze", "summary": "pong"})
            wr = ctx.get("winrate")
            tips = []
            actions = []
            health = 55.0
            if wr is not None:
                health += (float(wr) - 0.5) * 80
                if wr < 0.45:
                    tips.append("Winrate below 45% — only STRONG with confirms>=3 and MTF alignment.")
                    actions.append("tighten_filters")
                elif wr >= 0.55:
                    tips.append("Winrate acceptable — scale size gradually, not aggressively.")
                    actions.append("scale_up_small")
            if not ctx.get("metaTrained"):
                tips.append("Meta model not trained — close at least 12 demo trades then train.")
                actions.append("trainMetaFromOutcomes")
            if (ctx.get("metaRejects") or 0) > (ctx.get("strongSignals") or 1):
                tips.append("Meta rejects often — need more outcome samples or market is ranging.")
            if (ctx.get("missed") or 0) > 10 and (ctx.get("trades") or 0) < 5:
                tips.append("Many STRONG signals without trades — use delayed entry alerts.")
            if ctx.get("regimeDominant") == "range":
                tips.append("Dominant regime is range — prefer 15m+ and avoid low TF noise.")
                actions.append("prefer_higher_tf")
            brain = ctx.get("brain") or {}
            if brain.get("rejects", 0) > brain.get("approves", 0) * 2 and brain.get("reviews", 0) > 20:
                tips.append("AI brain rejecting heavily — filters working; wait for cleaner setups.")
            mtf = ctx.get("mtf") or {}
            if mtf.get("aligned") == "MIXED":
                tips.append("MTF mixed (15m vs 1h) — do not force STRONG.")
            if not tips:
                tips.append("Stay selective: STRONG + AI APPROVE + RR>=1.5 only.")
            health = max(15, min(95, int(round(health))))
            summary = (
                "AI analyze · health=%s%% · WR=%s · STRONG=%s · meta_reject=%s · missed=%s"
                % (
                    health,
                    None if wr is None else round(float(wr) * 100, 1),
                    ctx.get("strongSignals", 0),
                    ctx.get("metaRejects", 0),
                    ctx.get("missed", 0),
                )
            )
            return self._json(200, {
                "ok": True,
                "source": "model-server-analyze",
                "task": task,
                "summary": summary,
                "score": health,
                "tips": tips,
                "actions": actions,
                "metrics": {
                    "winrate": wr,
                    "trades": ctx.get("trades"),
                    "strong": ctx.get("strongSignals"),
                    "metaRejects": ctx.get("metaRejects"),
                    "missed": ctx.get("missed"),
                    "pnl": ctx.get("pnl"),
                },
                "context": ctx,
            })
        self._json(404, {"ok": False, "error": "not found"})

    def _json(self, code, obj):
        b = json.dumps(obj, ensure_ascii=False).encode("utf-8")
        self.send_response(code)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self._cors()
        self.send_header("Content-Length", str(len(b)))
        self.end_headers()
        self.wfile.write(b)

    def log_message(self, fmt, *args):
        print("[model-server]", args[0] if args else fmt)


def main():
    MODEL_DIR.mkdir(parents=True, exist_ok=True)
    models = list_models()
    found = sum(1 for v in models.values() if v["exists"])
    print(f"Model server · http://127.0.0.1:{PORT}")
    print(f"Model dir: {MODEL_DIR}")
    print(f"Found {found}/{len(TFS)} TF models")
    for tf, info in models.items():
        mark = "OK" if info["exists"] else "--"
        print(f"  [{mark}] {tf}: {info['path'] or 'missing'}")
    if found == 0:
        print("[model-server] No .pkl found. Extract full models.zip into analysis/models/")
    HTTPServer(("127.0.0.1", PORT), Handler).serve_forever()


if __name__ == "__main__":
    main()



================================================================================
FILE: onchain_sentiment.py
SIZE: 4228
SHA256: 3620627853AC09DE64DAD6297C3F8091CC6399CA49C84050B1D0A20DD32C5EC6
================================================================================
# onchain_sentiment.py
"""Fundamental proxies with explicit provenance and fail-closed availability."""
import json
import os
import re
import time
import urllib.error
import urllib.request


def _get_json(url, headers=None, timeout=8):
    req = urllib.request.Request(url, headers=headers or {"User-Agent": "BitKingPro/1.0"})
    with urllib.request.urlopen(req, timeout=timeout) as response:
        return json.loads(response.read().decode("utf-8"))


def get_exchange_netflow():
    """Return Fear & Greed as a sentiment proxy, never mislabel it as Netflow.

    No genuine exchange netflow provider is configured in this project. Open
    Interest is not exchange netflow, so it is intentionally not substituted.
    """
    try:
        fng_data = _get_json("https://api.alternative.me/fng/?limit=1", timeout=8)
        value = int(fng_data["data"][0]["value"])
        if not 0 <= value <= 100:
            raise ValueError("Fear & Greed value outside 0..100")
        return {
            "ok": True,
            "status": "proxy_only",
            "netflow_score": None,
            "fear_greed": value,
            "fear_greed_score": round((50 - value) / 50.0, 3),
            "source": "alternative_me_fng",
            "warning": "Fear & Greed is a sentiment proxy, not exchange netflow",
        }
    except Exception as exc:
        print(f"[FUND] Fear & Greed proxy unavailable: {exc}", flush=True)
        return {"ok": False, "status": "unavailable", "netflow_score": None, "fear_greed": None, "error": str(exc)}


def get_news_sentiment():
    """Fetch CoinGecko news if authorized; otherwise report unavailable."""
    try:
        url = os.getenv("COINGECKO_NEWS_URL", "https://api.coingecko.com/api/v3/news")
        headers = {"User-Agent": "BitKingPro/1.0"}
        api_key = os.getenv("COINGECKO_API_KEY", "").strip()
        if api_key:
            headers["x-cg-demo-api-key"] = api_key
        news_data = _get_json(url, headers=headers, timeout=8)
        articles = news_data.get("data") if isinstance(news_data, dict) else None
        if not isinstance(articles, list) or not articles:
            return {"ok": False, "status": "unavailable", "sentiment_score": None, "error": "No news articles returned"}

        positive = {"surge", "soar", "bullish", "pump", "rally", "gain", "up", "high", "breakout", "moon", "adoption", "approval", "record", "win"}
        negative = {"crash", "dump", "bearish", "plunge", "drop", "fall", "low", "selloff", "decline", "reject", "ban", "hack", "fear", "loss"}
        scores = []
        for article in articles[:10]:
            title = str(article.get("title", "")).lower()
            tokens = set(re.findall(r"[a-z]+", title))
            scores.append(len(tokens & positive) - len(tokens & negative))
        if not scores:
            return {"ok": False, "status": "unavailable", "sentiment_score": None, "error": "No usable article titles"}
        normalized = max(-1.0, min(1.0, (sum(scores) / len(scores)) / 2.0))
        return {"ok": True, "status": "ok", "sentiment_score": round(normalized, 3), "articles_checked": len(scores), "source": "coingecko_news_keyword_proxy"}
    except urllib.error.HTTPError as exc:
        detail = f"HTTP {exc.code} {exc.reason}"
        print(f"[FUND] News sentiment unavailable: {detail}", flush=True)
        return {"ok": False, "status": "unauthorized" if exc.code in (401, 403) else "unavailable", "sentiment_score": None, "error": detail}
    except Exception as exc:
        print(f"[FUND] News sentiment unavailable: {exc}", flush=True)
        return {"ok": False, "status": "unavailable", "sentiment_score": None, "error": str(exc)}


def get_all_fundamental_data():
    onchain = get_exchange_netflow()
    sentiment = get_news_sentiment()
    healthy = bool(onchain.get("ok") and sentiment.get("ok"))
    partial = bool(onchain.get("ok") or sentiment.get("ok"))
    return {
        "ok": partial,
        "status": "ok" if healthy else ("degraded" if partial else "unavailable"),
        "onchain": onchain,
        "sentiment": sentiment,
        "at": int(time.time() * 1000),
    }


if __name__ == "__main__":
    print(json.dumps(get_all_fundamental_data(), indent=2, ensure_ascii=False))



================================================================================
FILE: proxy.py
SIZE: 5872
SHA256: 864998589FB671D69E093DD4243CE488A436654063402AB3458325F4886BF0F0
================================================================================
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
proxy.py — پروکسی محلی برای Tabdeal API
بر اساس مستندات رسمی:
  - خواندن: /r/fapi/v1/... و /r/api/v1/...
  - نوشتن سفارش/اهرم: /fapi/v1/order و /fapi/v1/leverage (بدون /r/)
اجرا: python proxy.py
"""

import sys
import json
from http.server import HTTPServer, BaseHTTPRequestHandler
from urllib.request import Request, urlopen
from urllib.error import HTTPError, URLError

PORT = 8787
TABDEAL_BASE = 'https://api1.tabdeal.org'

# مسیرهای نوشتن که طبق docs نباید /r/ داشته باشند
WRITE_PATHS_NO_R = (
    '/fapi/v1/order',
    '/fapi/v1/leverage',
    '/fapi/v1/transfer',
    '/api/v1/order',
)

CORS_HEADERS = {
    'Access-Control-Allow-Origin': '*',
    'Access-Control-Allow-Methods': 'GET, POST, PUT, DELETE, OPTIONS',
    'Access-Control-Allow-Headers': 'Content-Type, X-MBX-APIKEY, Cache-Control',
    'Access-Control-Max-Age': '86400'
}


def resolve_target(path, method):
    """
    تعیین URL نهایی طبق مستندات Tabdeal
    """
    # جدا کردن query
    pure = path.split('?')[0]

    # اگر کلاینت /r/fapi/v1/order فرستاد برای POST -> به /fapi/v1/order تبدیل کن
    if method in ('POST', 'PUT', 'DELETE'):
        for wp in WRITE_PATHS_NO_R:
            if pure == wp or pure.endswith(wp):
                # مسیر بدون /r/
                q = path[len(pure):] if '?' in path else ''
                return TABDEAL_BASE + wp + q
            # /r/fapi/v1/order -> /fapi/v1/order
            if pure == '/r' + wp or pure.endswith('/r' + wp):
                q = path[len(pure):] if '?' in path else ''
                return TABDEAL_BASE + wp + q

    # مسیرهایی که با /r/ شروع می‌شوند -> همان
    if path.startswith('/r/'):
        return TABDEAL_BASE + path

    # /fapi/... یا /api/... برای GET -> معمولاً /r/ دارند
    if path.startswith('/fapi/') or path.startswith('/api/'):
        if method == 'GET':
            return TABDEAL_BASE + '/r' + path
        return TABDEAL_BASE + path

    return TABDEAL_BASE + path


class ProxyHandler(BaseHTTPRequestHandler):
    def _set_cors(self):
        for k, v in CORS_HEADERS.items():
            self.send_header(k, v)

    def _forward(self, method):
        path = self.path
        target = resolve_target(path, method)

        body = None
        cl = self.headers.get('Content-Length')
        if cl:
            body = self.rfile.read(int(cl))

        headers = {}
        for h in ['X-MBX-APIKEY', 'Content-Type', 'User-Agent', 'Accept']:
            v = self.headers.get(h)
            if v:
                headers[h] = v
        if 'User-Agent' not in headers:
            headers['User-Agent'] = 'TabdealTerminal/1.0'

        sys.stdout.write(f"[proxy] {method} {path} -> {target}\n")
        sys.stdout.flush()

        try:
            req = Request(target, data=body, headers=headers, method=method)
            with urlopen(req, timeout=30) as resp:
                data = resp.read()
                self.send_response(resp.status)
                self._set_cors()
                ct = resp.headers.get('Content-Type', 'application/json')
                self.send_header('Content-Type', ct)
                self.send_header('Content-Length', str(len(data)))
                self.end_headers()
                self.wfile.write(data)
        except HTTPError as e:
            err_body = e.read()
            self.send_response(e.code)
            self._set_cors()
            self.send_header('Content-Type', 'application/json')
            self.send_header('Content-Length', str(len(err_body)))
            self.end_headers()
            self.wfile.write(err_body)
            try:
                sys.stdout.write(f"[proxy] ERR {e.code}: {err_body[:300]}\n")
                sys.stdout.flush()
            except Exception:
                pass
        except URLError as e:
            err_msg = json.dumps({'error': 'proxy failed', 'detail': str(e.reason)}).encode()
            self.send_response(502)
            self._set_cors()
            self.send_header('Content-Type', 'application/json')
            self.send_header('Content-Length', str(len(err_msg)))
            self.end_headers()
            self.wfile.write(err_msg)
        except Exception as e:
            err_msg = json.dumps({'error': 'proxy error', 'detail': str(e)}).encode()
            self.send_response(500)
            self._set_cors()
            self.send_header('Content-Type', 'application/json')
            self.send_header('Content-Length', str(len(err_msg)))
            self.end_headers()
            self.wfile.write(err_msg)

    def do_OPTIONS(self):
        self.send_response(200)
        self._set_cors()
        self.send_header('Content-Length', '0')
        self.end_headers()

    def do_GET(self):
        self._forward('GET')

    def do_POST(self):
        self._forward('POST')

    def do_PUT(self):
        self._forward('PUT')

    def do_DELETE(self):
        self._forward('DELETE')

    def log_message(self, fmt, *args):
        sys.stdout.write("[proxy] " + (fmt % args) + "\n")
        sys.stdout.flush()


if __name__ == '__main__':
    # Windows console safety (cp1256 cannot print emoji)
    try:
        sys.stdout.reconfigure(encoding='utf-8', errors='replace')
        sys.stderr.reconfigure(encoding='utf-8', errors='replace')
    except Exception:
        pass
    print('[proxy] Tabdeal Proxy on http://127.0.0.1:%s' % PORT)
    print('   -> %s' % TABDEAL_BASE)
    print('   Write paths (no /r/): %s' % (WRITE_PATHS_NO_R,))
    print('   Ctrl+C to stop')
    try:
        server = HTTPServer(('127.0.0.1', PORT), ProxyHandler)
        server.serve_forever()
    except KeyboardInterrupt:
        print('[proxy] stopped')



================================================================================
FILE: rl_agent.py
SIZE: 11785
SHA256: 60B53F3D4B79865A0BA6B07842F6CE7AA66A0F0C5A9BE0084032AA3274ED9CFD
================================================================================
# rl_agent.py
import numpy as np
import pandas as pd
import torch
import torch.nn as nn
import torch.optim as optim
from collections import deque
import random
import urllib.request
import json
import os
import time

# ═══════════════════════════════════════════
# ۱. تعریف شبکه DQN
# ═══════════════════════════════════════════
class DQN(nn.Module):
    def __init__(self, state_size=10, action_size=3, hidden_size=64):
        super(DQN, self).__init__()
        self.fc1 = nn.Linear(state_size, hidden_size)
        self.fc2 = nn.Linear(hidden_size, hidden_size)
        self.fc3 = nn.Linear(hidden_size, action_size)
        self.relu = nn.ReLU()
    
    def forward(self, x):
        x = self.relu(self.fc1(x))
        x = self.relu(self.fc2(x))
        return self.fc3(x)

# ═══════════════════════════════════════════
# ۲. حافظه تجربه (Experience Replay)
# ═══════════════════════════════════════════
class ReplayBuffer:
    def __init__(self, capacity=10000):
        self.buffer = deque(maxlen=capacity)
    
    def push(self, state, action, reward, next_state, done):
        self.buffer.append((state, action, reward, next_state, done))
    
    def sample(self, batch_size):
        batch = random.sample(self.buffer, batch_size)
        state, action, reward, next_state, done = map(np.stack, zip(*batch))
        return state, action, reward, next_state, done
    
    def __len__(self):
        return len(self.buffer)

# ═══════════════════════════════════════════
# ۳. عامل RL (Agent)
# ═══════════════════════════════════════════
class RLAgent:
    def __init__(self, state_size=10, action_size=3):
        self.state_size = state_size
        self.action_size = action_size
        self.device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
        
        # شبکه‌ها
        self.policy_net = DQN(state_size, action_size).to(self.device)
        self.target_net = DQN(state_size, action_size).to(self.device)
        self.target_net.load_state_dict(self.policy_net.state_dict())
        self.target_net.eval()
        
        # بهینه‌ساز
        self.optimizer = optim.Adam(self.policy_net.parameters(), lr=0.001)
        self.criterion = nn.MSELoss()
        
        # حافظه
        self.memory = ReplayBuffer(capacity=10000)
        
        # پارامترها
        self.batch_size = 32
        self.gamma = 0.95
        self.epsilon = 1.0
        self.epsilon_min = 0.01
        self.epsilon_decay = 0.995
        self.update_target_every = 10
        self.steps_done = 0
        
        # بارگذاری مدل (اگر وجود دارد)
        self.model_path = "rl_agent.pth"
        self.load()
    
    def load(self):
        """بارگذاری مدل از فایل"""
        if os.path.exists(self.model_path):
            try:
                checkpoint = torch.load(self.model_path, map_location=self.device)
                self.policy_net.load_state_dict(checkpoint['policy_net'])
                self.target_net.load_state_dict(checkpoint['target_net'])
                self.epsilon = checkpoint.get('epsilon', self.epsilon_min)
                self.steps_done = checkpoint.get('steps_done', 0)
                print(f"✅ RL Agent loaded from {self.model_path}", flush=True)
            except Exception as e:
                print(f"⚠️ Failed to load RL Agent: {e}", flush=True)
    
    def save(self):
        """ذخیره مدل در فایل"""
        try:
            torch.save({
                'policy_net': self.policy_net.state_dict(),
                'target_net': self.target_net.state_dict(),
                'epsilon': self.epsilon,
                'steps_done': self.steps_done,
            }, self.model_path)
        except Exception as e:
            print(f"⚠️ Failed to save RL Agent: {e}", flush=True)
    
    def act(self, state, training=False):
        """انتخاب اکشن بر اساس سیاست epsilon-greedy"""
        if training and random.random() < self.epsilon:
            return random.randrange(self.action_size)
        
        with torch.no_grad():
            state_tensor = torch.tensor(state, dtype=torch.float32).unsqueeze(0).to(self.device)
            q_values = self.policy_net(state_tensor)
            return q_values.argmax().item()
    
    def remember(self, state, action, reward, next_state, done):
        """ذخیره تجربه در حافظه"""
        self.memory.push(state, action, reward, next_state, done)
    
    def replay(self):
        """آموزش مدل از تجربه‌های قبلی"""
        if len(self.memory) < self.batch_size:
            return
        
        state, action, reward, next_state, done = self.memory.sample(self.batch_size)
        
        states = torch.tensor(state, dtype=torch.float32).to(self.device)
        actions = torch.tensor(action, dtype=torch.long).to(self.device)
        rewards = torch.tensor(reward, dtype=torch.float32).to(self.device)
        next_states = torch.tensor(next_state, dtype=torch.float32).to(self.device)
        dones = torch.tensor(done, dtype=torch.float32).to(self.device)
        
        # Q-values فعلی
        q_values = self.policy_net(states).gather(1, actions.unsqueeze(1)).squeeze(1)
        
        # Q-values هدف
        with torch.no_grad():
            next_q_values = self.target_net(next_states).max(1)[0]
            target_q = rewards + self.gamma * next_q_values * (1 - dones)
        
        # محاسبه خطا و به‌روزرسانی
        loss = self.criterion(q_values, target_q)
        self.optimizer.zero_grad()
        loss.backward()
        self.optimizer.step()
        
        # کاهش epsilon
        self.epsilon = max(self.epsilon_min, self.epsilon * self.epsilon_decay)
        self.steps_done += 1
        
        # به‌روزرسانی شبکه هدف
        if self.steps_done % self.update_target_every == 0:
            self.target_net.load_state_dict(self.policy_net.state_dict())

# ═══════════════════════════════════════════
# ۴. ساخت State از داده‌های بازار
# ═══════════════════════════════════════════
def build_state(candles, indicators=None):
    """
    ساخت state از داده‌های بازار
    state شامل: 
    - تغییرات قیمت (۳ گام)
    - RSI
    - MACD
    - حجم
    - نوسان (ATR)
    """
    if len(candles) < 20:
        return np.zeros(10)
    
    closes = np.array([c['close'] for c in candles[-20:]])
    volumes = np.array([c['volume'] for c in candles[-20:]])
    
    # تغییرات قیمت
    returns = np.diff(closes) / closes[:-1]
    ret1 = returns[-1] if len(returns) >= 1 else 0
    ret3 = (closes[-1] - closes[-4]) / closes[-4] if len(closes) >= 4 else 0
    ret5 = (closes[-1] - closes[-6]) / closes[-6] if len(closes) >= 6 else 0
    
    # نوسان
    atr = np.std(returns[-14:]) if len(returns) >= 14 else 0.01
    
    # حجم
    vol_ratio = volumes[-1] / (np.mean(volumes[-10:]) + 1e-9)
    vol_ratio = np.log(np.clip(vol_ratio, 0.1, 10))
    
    # RSI
    deltas = np.diff(closes)
    gains = np.where(deltas > 0, deltas, 0)
    losses = np.where(deltas < 0, -deltas, 0)
    avg_gain = np.mean(gains[-14:]) if len(gains) >= 14 else 0
    avg_loss = np.mean(losses[-14:]) if len(losses) >= 14 else 1e-9
    rs = avg_gain / (avg_loss + 1e-9)
    rsi = 100 - 100 / (1 + rs)
    rsi_norm = (rsi - 50) / 50
    
    # موقعیت قیمت نسبت به ۲۰ کندل اخیر
    price_range = np.max(closes) - np.min(closes)
    price_position = (closes[-1] - np.min(closes)) / (price_range + 1e-9)
    
    # نسبت حجم به نوسان (سیگنال قدرت)
    volume_power = vol_ratio * abs(ret1) / (atr + 1e-9)
    
    state = np.array([
        ret1 * 100,
        ret3 * 100,
        ret5 * 100,
        atr * 100,
        vol_ratio,
        rsi_norm,
        price_position,
        volume_power,
        np.std(returns[-5:]) if len(returns) >= 5 else 0,
        np.mean(returns[-5:]) if len(returns) >= 5 else 0,
    ], dtype=np.float32)
    
    return np.clip(state, -5, 5)

# ═══════════════════════════════════════════
# ۵. تابع دریافت داده و تصمیم‌گیری
# ═══════════════════════════════════════════
def get_rl_decision(symbol="BTCUSDT", interval="15m", limit=100):
    """دریافت داده و تصمیم‌گیری با RL"""
    try:
        url = f"https://fapi.binance.com/fapi/v1/klines?symbol={symbol}&interval={interval}&limit={limit}"
        req = urllib.request.Request(url, headers={"User-Agent": "Mozilla/5.0"})
        with urllib.request.urlopen(req, timeout=10) as r:
            data = json.loads(r.read().decode())
        
        candles = [{
            "open": float(k[1]), "high": float(k[2]), "low": float(k[3]),
            "close": float(k[4]), "volume": float(k[5])
        } for k in data]
        
        state = build_state(candles)
        
        # بارگذاری عامل RL
        agent = RLAgent(state_size=10, action_size=3)
        
        # تصمیم‌گیری (بدون آموزش)
        action = agent.act(state, training=False)
        
        # اکشن‌ها: 0=HOLD, 1=BUY, 2=SELL
        action_map = {0: "HOLD", 1: "BUY", 2: "SELL"}
        
        # محاسبه Q-values برای نمایش اطمینان
        with torch.no_grad():
            state_tensor = torch.tensor(state, dtype=torch.float32).unsqueeze(0).to(agent.device)
            q_values = agent.policy_net(state_tensor).cpu().numpy()[0]
        
        # نرمال‌سازی Q-values
        q_norm = (q_values - np.min(q_values)) / (np.max(q_values) - np.min(q_values) + 1e-9)
        confidence = float(q_norm[action])
        
        return {
            "ok": True,
            "action": action_map[action],
            "confidence": round(confidence, 3),
            "q_values": [round(float(q), 3) for q in q_values],
            "state": [round(float(s), 3) for s in state],
            "price": candles[-1]["close"],
            "at": int(time.time() * 1000)
        }
    except Exception as e:
        print(f"❌ RL decision error: {e}", flush=True)
        return {"ok": False, "error": str(e), "action": "HOLD", "confidence": 0}

# ═══════════════════════════════════════════
# ۶. تست مستقیم
# ═══════════════════════════════════════════
if __name__ == "__main__":
    print(json.dumps(get_rl_decision(), indent=2, ensure_ascii=False))


================================================================================
FILE: run.bat
SIZE: 1066
SHA256: ACB13AE1ADA4910B66E50234BC06FCDB4C88CB5DCD5D4CD721AAD408D0129948
================================================================================
@echo off
chcp 65001 >nul
cd /d "%~dp0"
set PYTHONIOENCODING=utf-8
set PYTHONUTF8=1
title BitKing Pro Launcher

echo ========================================
echo   BitKing Pro - Full Stack Launcher
echo ========================================
echo.
echo   Folder: %CD%
echo.

if exist server.py (
  echo [1] Starting Kronos on port 5001...
  start "Kronos" /MIN py -3 server.py
  if errorlevel 1 start "Kronos" /MIN python server.py
  timeout /t 4 /nobreak >nul
) else (
  echo [1] server.py not found - skip Kronos
)

echo.
echo [2] Starting main.py ...
echo     Browser opens once from main.py
echo.
echo   UI:           http://localhost:8000
echo   proxy:        http://127.0.0.1:8787
echo   tabdeal-ws:   http://127.0.0.1:8788
echo   model-server: http://127.0.0.1:8790
echo   brain:        http://127.0.0.1:8791
echo   Kronos:       http://127.0.0.1:5001
echo.
echo   Stop: Ctrl+C
echo ========================================
echo.

py -3 main.py
if errorlevel 1 python main.py

echo.
echo Services stopped.
pause



================================================================================
FILE: server.py
SIZE: 13095
SHA256: 5BE07F1C80BB8AFFCA05F0F60BE804B2AD17F91DE31EED35654D47779F8BCAF8
================================================================================
# server.py
import json
import time
import threading
import os
import gc
from fastapi import FastAPI, HTTPException
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel
from typing import List
import pandas as pd
import numpy as np
import torch
import urllib.request

torch.set_num_threads(os.cpu_count() or 4)
torch.set_num_interop_threads(1)

from model import Kronos, KronosTokenizer, KronosPredictor
from liquidation_scanner import get_liquidation_zones, get_price_proximity_zones
from advanced_machines import detect_market_regime, get_cross_asset_correlation, get_order_book_imbalance
from onchain_sentiment import get_all_fundamental_data
from lstm_forecaster import predict_with_lstm, train_model
from bayesian_regime import get_regime_state
from rl_agent import get_rl_decision

app = FastAPI(title="Kronos Predictor + Advanced Machines + LSTM + Bayesian + RL")
ALLOWED_ORIGINS = [x.strip() for x in os.getenv(
    "TABDEAL_ALLOWED_ORIGINS", "http://127.0.0.1:8000,http://localhost:8000"
).split(",") if x.strip()]

app.add_middleware(
    CORSMiddleware,
    allow_origins=ALLOWED_ORIGINS,
    allow_methods=["*"],
    allow_headers=["*"],
)

model_wrapper = None

# 🆕 کش کردن پیش‌بینی‌ها برای سرعت بالا
PREDICT_CACHE = {}
CACHE_TTL_SEC = 60

def get_cache_key(candles):
    return str(hash(str(candles[-5:]))) + str(len(candles))

def get_model():
    global model_wrapper
    if model_wrapper is None:
        print("⏳ Loading Kronos model...", flush=True)
        try:
            tokenizer = KronosTokenizer.from_pretrained("NeoQuasar/Kronos-Tokenizer-base")
            model = Kronos.from_pretrained("NeoQuasar/Kronos-small")
            model_wrapper = KronosPredictor(model, tokenizer, device="cpu", max_context=256)
            print("✅ Kronos loaded successfully", flush=True)
        except Exception as e:
            print(f"❌ Failed to load Kronos: {e}", flush=True)
            raise HTTPException(status_code=500, detail=str(e))
    return model_wrapper

class Candle(BaseModel):
    time: int
    open: float
    high: float
    low: float
    close: float
    volume: float = 0.0

class PredictRequest(BaseModel):
    candles: List[Candle]
    horizon: int = 8


def _kronos_forecast(wrapper, candles, horizon):
    """Run one leakage-free forecast using only candles supplied in candles."""
    df = pd.DataFrame([c.model_dump() if hasattr(c, "model_dump") else c for c in candles])
    if len(df) < 50:
        raise ValueError("Not enough candles")
    df = df.tail(200).reset_index(drop=True)
    df["timestamps"] = pd.to_datetime(df["time"], unit="s")
    interval_sec = int(df["time"].iloc[-1] - df["time"].iloc[-2]) if len(df) >= 2 else 900
    if interval_sec < 60 or interval_sec > 86400 * 2:
        interval_sec = 900
    y_timestamps = pd.Series(pd.date_range(
        start=df["timestamps"].iloc[-1], periods=horizon + 1,
        freq=pd.Timedelta(seconds=interval_sec)
    )[1:])
    pred_df = wrapper.predict(
        df=df[["open", "high", "low", "close", "volume"]],
        x_timestamp=df["timestamps"].reset_index(drop=True),
        y_timestamp=y_timestamps, pred_len=horizon, T=1.0, top_p=0.9, sample_count=1
    )
    return pred_df.reset_index(drop=True), interval_sec

@app.get("/health")
async def health():
    return {
        "ok": True, 
        "kronos_available": True, 
        "liquidation_available": True, 
        "advanced_metrics": True, 
        "fundamental": True, 
        "lstm": True,
        "bayesian": True,
        "rl": True
    }

@app.post("/predict")
async def predict(req: PredictRequest):
    try:
        wrapper = get_model()
        
        cache_key = get_cache_key(req.candles)
        now = time.time()
        if cache_key in PREDICT_CACHE:
            cached_res, ts = PREDICT_CACHE[cache_key]
            if now - ts < CACHE_TTL_SEC:
                print(f"⚡ Predict cache hit!", flush=True)
                return cached_res

        df = pd.DataFrame([c.model_dump() for c in req.candles])
        if len(df) < 50:
            raise HTTPException(status_code=400, detail="Not enough candles")

        df = df.tail(200).reset_index(drop=True)
        df['timestamps'] = pd.to_datetime(df['time'], unit='s')

        interval_sec = 900
        if len(df) >= 2:
            interval_sec = int(df['time'].iloc[-1] - df['time'].iloc[-2])
            if interval_sec < 60 or interval_sec > 86400 * 2:
                interval_sec = 900

        last_time = df['timestamps'].iloc[-1]
        y_timestamps = pd.Series(pd.date_range(
            start=last_time, periods=req.horizon + 1,
            freq=pd.Timedelta(seconds=interval_sec)
        )[1:])

        x_timestamp = df['timestamps'].reset_index(drop=True)
        input_df = df[['open', 'high', 'low', 'close', 'volume']].copy()

        print(f"🔮 Predicting {req.horizon} candles from {len(input_df)} input...", flush=True)

        with torch.no_grad():
            pred_df = wrapper.predict(
                df=input_df, x_timestamp=x_timestamp, y_timestamp=y_timestamps,
                pred_len=req.horizon, T=1.0, top_p=0.9, sample_count=1
            )

        forecast = []
        timestamps = []
        for i in range(len(pred_df)):
            row = pred_df.iloc[i]
            forecast.append({
                "open": float(row['open']), "high": float(row['high']),
                "low": float(row['low']), "close": float(row['close']),
            })
            if i < len(y_timestamps):
                timestamps.append(int(y_timestamps.iloc[i].timestamp()))

        res = {
            "ok": True, "forecast": forecast, "timestamps": timestamps,
            "model": "kronos-small", "input_candles": len(input_df),
        }
        
        PREDICT_CACHE[cache_key] = (res, now)
        gc.collect()
        
        return res

    except HTTPException: raise
    except Exception as e:
        print(f"❌ Prediction error: {e}", flush=True)
        raise HTTPException(status_code=500, detail=str(e))

@app.post("/evaluate")
async def evaluate(req: PredictRequest, max_samples: int = 12):
    """Rolling-origin evaluation of OHLC forecasts without future-data leakage."""
    try:
        horizon = max(1, min(16, int(req.horizon)))
        rows = list(req.candles)
        if len(rows) < 60 + horizon:
            raise HTTPException(status_code=400, detail="Need at least 60+horizon candles")
        wrapper = get_model()
        max_samples = max(3, min(30, int(max_samples)))
        last_origin = len(rows) - horizon
        origins = np.linspace(50, last_origin, min(max_samples, last_origin - 49), dtype=int)
        fields = ("open", "high", "low", "close")
        errors = {f: [] for f in fields}
        pct_errors = {f: [] for f in fields}
        dir_hits = dir_total = windows = 0
        for origin in sorted(set(int(x) for x in origins)):
            history, actual = rows[:origin], rows[origin:origin + horizon]
            try:
                pred_df, _ = _kronos_forecast(wrapper, history, horizon)
            except Exception:
                continue
            n = min(len(pred_df), len(actual))
            if not n:
                continue
            base_close = float(history[-1].close)
            prev_actual = base_close
            for i in range(n):
                p, a = pred_df.iloc[i], actual[i]
                for f in fields:
                    pv, av = float(p[f]), float(getattr(a, f))
                    err = pv - av
                    errors[f].append(err)
                    pct_errors[f].append(abs(err) / max(abs(av), 1e-9))
                prev_pred = base_close if i == 0 else float(pred_df.iloc[i - 1]["close"])
                pdirection = np.sign(float(p["close"]) - prev_pred)
                adirection = np.sign(float(a.close) - prev_actual)
                if pdirection != 0 and adirection != 0:
                    dir_hits += int(pdirection == adirection)
                    dir_total += 1
                prev_actual = float(a.close)
            windows += 1
        if not errors["close"]:
            raise HTTPException(status_code=502, detail="No valid Kronos evaluation windows")
        metrics = {}
        for f in fields:
            arr, parr = np.asarray(errors[f], dtype=float), np.asarray(pct_errors[f], dtype=float)
            metrics[f] = {
                "mae": float(np.mean(np.abs(arr))),
                "rmse": float(np.sqrt(np.mean(arr ** 2))),
                "mape_pct": float(np.mean(parr) * 100.0),
                "samples": int(arr.size),
            }
        return {
            "ok": True, "model": "kronos-small", "horizon": horizon,
            "windows": windows, "directional_accuracy": (dir_hits / dir_total if dir_total else None),
            "direction_samples": dir_total, "ohlc": metrics,
            "warning": "Rolling-origin estimate only; preserve a final untouched test set.",
        }
    except HTTPException:
        raise
    except Exception as e:
        print(f"❌ Evaluation error: {e}", flush=True)
        raise HTTPException(status_code=500, detail=str(e))


@app.get("/liquidation-zones")
async def liquidation_zones(price: float = 0, threshold: float = 0.5):
    try:
        if price > 0:
            zones = get_price_proximity_zones(price, threshold)
            return {"ok": True, "price": price, "threshold_pct": threshold, "proximity_zones": zones, "total": len(zones)}
        return get_liquidation_zones()
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

@app.get("/advanced-metrics")
async def advanced_metrics(symbol: str = "BTCUSDT"):
    try:
        url = f"https://fapi.binance.com/fapi/v1/klines?symbol={symbol}&interval=15m&limit=100"
        req = urllib.request.Request(url, headers={"User-Agent": "Mozilla/5.0"})
        with urllib.request.urlopen(req, timeout=10) as r:
            data = json.loads(r.read().decode())
            closes = np.array([float(k[4]) for k in data])
            returns = np.diff(np.log(closes))
            
        regime = detect_market_regime(returns)
        correlation = get_cross_asset_correlation(symbol)
        imbalance = get_order_book_imbalance(symbol)
        
        return {
            "ok": True,
            "regime": regime,
            "correlation_eth": round(correlation, 3),
            "ob_imbalance": round(imbalance, 3),
            "at": int(time.time() * 1000)
        }
    except Exception as e:
        print(f"❌ Advanced metrics error: {e}", flush=True)
        return {"ok": False, "error": str(e)}

@app.get("/fundamental-data")
async def fundamental_data():
    try:
        return get_all_fundamental_data()
    except Exception as e:
        print(f"❌ Fundamental data error: {e}", flush=True)
        return {"ok": False, "error": str(e)}

@app.post("/predict-lstm")
async def predict_lstm(req: PredictRequest):
    try:
        candles_list = [c.model_dump() for c in req.candles]
        if len(candles_list) < 31:
            raise HTTPException(status_code=400, detail="Need at least 31 candles for LSTM")
        
        result = predict_with_lstm(candles_list)
        if not result.get("ok"):
            raise HTTPException(status_code=503, detail={"message": "LSTM prediction unavailable", "result": result})
        return result
    except HTTPException: raise
    except Exception as e:
        print(f"❌ LSTM prediction error: {e}", flush=True)
        return {"ok": False, "error": str(e)}

@app.get("/bayesian-regime")
async def bayesian_regime(symbol: str = "BTCUSDT"):
    try:
        return get_regime_state(symbol)
    except Exception as e:
        print(f"❌ Bayesian regime error: {e}", flush=True)
        return {"ok": False, "error": str(e)}

@app.get("/rl-decision")
async def rl_decision(symbol: str = "BTCUSDT"):
    try:
        return get_rl_decision(symbol)
    except Exception as e:
        print(f"❌ RL decision error: {e}", flush=True)
        return {"ok": False, "error": str(e)}

def train_lstm_background():
    time.sleep(5)
    try:
        print("🎓 Training LSTM model in background...", flush=True)
        success = train_model()
        if success:
            print("✅ LSTM model trained successfully", flush=True)
        else:
            print("⚠️ LSTM training failed (will use Kronos only)", flush=True)
    except Exception as e:
        print(f"⚠️ LSTM training error: {e}", flush=True)

if not os.path.exists("lstm_model.pth"):
    threading.Thread(target=train_lstm_background, daemon=True).start()

def warmup():
    time.sleep(1)
    print("🔥 Warming up Kronos...", flush=True)
    try:
        get_model()
        print("✅ Model ready for requests", flush=True)
    except Exception as e:
        print(f"⚠️ Warmup failed: {e}", flush=True)

threading.Thread(target=warmup, daemon=True).start()

if __name__ == "__main__":
    import uvicorn
    print("🚀 Starting Advanced Server on http://127.0.0.1:5001", flush=True)
    uvicorn.run(app, host="127.0.0.1", port=5001, log_level="info")



================================================================================
FILE: tabdeal-ws.py
SIZE: 6730
SHA256: 2FA6E914D810F55ECC3D7EBC5BF2D87AB9D594421A265D18551E11D59FB5E63F
================================================================================
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""Tabdeal WebSocket + local HTTP bridge for prices and order-book depth."""
import json
import sys
import time
import threading
from http.server import HTTPServer, BaseHTTPRequestHandler
from urllib.parse import urlparse, parse_qs

try:
    import websocket
except ImportError:
    print("pip install websocket-client")
    sys.exit(1)

SPOT_SYMBOLS = ["btcusdt", "ethusdt", "bnbusdt", "solusdt"]
FUT_SYMBOLS = ["BTC_USDT", "ETH_USDT", "BNB_USDT", "SOL_USDT"]
SPOT_WS = "wss://api1.tabdeal.org/stream/"
FUT_WS = "wss://api1.tabdeal.org/special_margin/stream/"
HTTP_PORT = 8788
FUT_PERIOD = "100ms"
SPOT_PERIOD = "200ms"

prices = {"spot": {}, "futures": {}, "spot_depth": {}, "futures_depth": {}}
prices_lock = threading.Lock()


def on_spot_message(ws, message):
    try:
        if not message or not isinstance(message, str):
            return
        data = json.loads(message)
        if not isinstance(data, dict) or "stream" not in data or "data" not in data:
            return
        payload = data["data"]
        if not isinstance(payload, dict):
            return
        symbol = data["stream"].split("@")[0].upper()
        bids, asks = payload.get("b", []), payload.get("a", [])
        if not bids or not asks:
            return
        bid, ask = float(bids[0][0]), float(asks[0][0])
        with prices_lock:
            prices["spot"][symbol] = {"bid": bid, "ask": ask, "mid": (bid + ask) / 2, "ts": int(time.time() * 1000)}
            prices["spot_depth"][symbol] = {"symbol": symbol, "market": "spot", "bids": bids[:20], "asks": asks[:20], "ts": int(time.time() * 1000)}
    except Exception as e:
        print(f"[SPOT] error: {e}")


def on_spot_open(ws):
    topics = [f"{s}@depth@{SPOT_PERIOD}" for s in SPOT_SYMBOLS]
    ws.send(json.dumps({"method": "SUBSCRIBE", "params": topics, "id": 1}))
    print(f"[SPOT] connected; subscribed: {topics}", flush=True)


def on_fut_message(ws, message):
    try:
        if not message or not isinstance(message, str):
            return
        data = json.loads(message)
        if not isinstance(data, dict) or "stream" not in data or "data" not in data:
            return
        payload = data["data"]
        if isinstance(payload, str):
            payload = json.loads(payload)
        if not isinstance(payload, dict):
            return
        symbol = str(payload.get("s", "")).upper()
        bids, asks = payload.get("b", []), payload.get("a", [])
        if not symbol or not bids or not asks:
            return
        bid, ask = float(bids[0][0]), float(asks[0][0])
        with prices_lock:
            prices["futures"][symbol] = {"bid": bid, "ask": ask, "mid": (bid + ask) / 2, "ts": int(time.time() * 1000)}
            prices["futures_depth"][symbol] = {"symbol": symbol, "market": "futures", "bids": bids[:20], "asks": asks[:20], "ts": int(time.time() * 1000)}
    except Exception as e:
        print(f"[FUT] error: {e}")


def on_fut_open(ws):
    topics = [f"special_margin@{s}@depth@{FUT_PERIOD}" for s in FUT_SYMBOLS]
    ws.send(json.dumps({"method": "SUBSCRIBE", "params": topics, "id": 1}))
    print(f"[FUT] connected; subscribed: {topics}", flush=True)


def on_error(ws, error):
    print(f"[WS] error: {error}", flush=True)


def run_ws(url, on_open, on_message, label):
    while True:
        try:
            ws = websocket.WebSocketApp(url, on_open=on_open, on_message=on_message, on_error=on_error,
                                        on_close=lambda ws, code, msg: print(f"[{label}] closed: {code} {msg}", flush=True))
            ws.run_forever()
        except Exception as e:
            print(f"[{label}] run error: {e}", flush=True)
        time.sleep(5)


CORS_HEADERS = {"Access-Control-Allow-Origin": "*", "Access-Control-Allow-Methods": "GET, OPTIONS", "Access-Control-Allow-Headers": "Content-Type"}


class BridgeHandler(BaseHTTPRequestHandler):
    def _send_json(self, data, status=200):
        body = json.dumps(data, ensure_ascii=False).encode("utf-8")
        self.send_response(status)
        for k, v in CORS_HEADERS.items(): self.send_header(k, v)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def do_OPTIONS(self):
        self.send_response(200)
        for k, v in CORS_HEADERS.items(): self.send_header(k, v)
        self.send_header("Content-Length", "0")
        self.end_headers()

    def do_GET(self):
        parsed = urlparse(self.path)
        path, qs = parsed.path, parse_qs(parsed.query)
        if path == "/price":
            symbol = (qs.get("symbol", [""])[0] or "").upper()
            market = (qs.get("market", ["spot"])[0] or "spot").lower()
            with prices_lock: data = prices.get(market, {}).get(symbol)
            if not data: return self._send_json({"error": "not found", "symbol": symbol, "market": market}, 404)
            return self._send_json({"symbol": symbol, "market": market, **data})
        if path == "/depth":
            symbol = (qs.get("symbol", [""])[0] or "").upper()
            market = (qs.get("market", ["spot"])[0] or "spot").lower()
            key = market + "_depth"
            with prices_lock: data = prices.get(key, {}).get(symbol)
            if not data: return self._send_json({"error": "no depth", "symbol": symbol, "market": market}, 404)
            return self._send_json(data)
        if path == "/prices":
            with prices_lock: data = {"spot": dict(prices["spot"]), "futures": dict(prices["futures"]), "ts": int(time.time() * 1000)}
            return self._send_json(data)
        if path == "/health":
            with prices_lock:
                return self._send_json({"ok": True, "spot_count": len(prices["spot"]), "futures_count": len(prices["futures"]), "spot_depth_count": len(prices["spot_depth"]), "futures_depth_count": len(prices["futures_depth"]), "ts": int(time.time() * 1000)})
        return self._send_json({"error": "not found"}, 404)

    def log_message(self, fmt, *args):
        pass


def run_http():
    HTTPServer(("127.0.0.1", HTTP_PORT), BridgeHandler).serve_forever()


if __name__ == "__main__":
    print(f"[WS] Tabdeal bridge; spot={SPOT_WS}; futures={FUT_WS}; HTTP=:{HTTP_PORT}", flush=True)
    threading.Thread(target=run_ws, args=(SPOT_WS, on_spot_open, on_spot_message, "SPOT"), daemon=True).start()
    threading.Thread(target=run_ws, args=(FUT_WS, on_fut_open, on_fut_message, "FUT"), daemon=True).start()
    threading.Thread(target=run_http, daemon=True).start()
    try:
        while True: time.sleep(1)
    except KeyboardInterrupt:
        print("[WS] stopped")



================================================================================
FILE: tests\test_backtest_ohlc_15m.py
SIZE: 1839
SHA256: 82C559C306BF2A763885D877450665A7A12E69E4EC30E38FC44A85C26737A995
================================================================================
import sys
import unittest
from pathlib import Path
import numpy as np
import pandas as pd
ROOT = Path(__file__).resolve().parents[1]
sys.path.insert(0, str(ROOT))
from backtest_ohlc_15m import PersistencePredictor, evaluate_symbol, validate_and_prepare

class Backtest15mTests(unittest.TestCase):
    def setUp(self):
        n=360; ts=1_700_000_100+np.arange(n)*900
        close=100+np.arange(n)*0.01+np.sin(np.arange(n)/5)*0.03
        op=np.r_[close[0],close[:-1]]
        self.frame=pd.DataFrame({'symbol':'TESTUSDT','timestamp':ts,'open':op,
            'high':np.maximum(op,close)+0.1,'low':np.minimum(op,close)-0.1,
            'close':close,'volume':1000.0})

    def test_duplicate_timestamps_removed(self):
        f=pd.concat([self.frame,self.frame.iloc[[10]]],ignore_index=True)
        clean,diag=validate_and_prepare(f,'TESTUSDT')
        self.assertEqual(len(clean),len(self.frame))
        self.assertEqual(diag['duplicate_timestamps_removed'],1)

    def test_invalid_ohlc_removed(self):
        f=self.frame.copy(); f.loc[5,'high']=f.loc[5,'low']-1
        clean,diag=validate_and_prepare(f,'TESTUSDT')
        self.assertEqual(diag['invalid_ohlc_rows_removed'],1)

    def test_walk_forward_outputs_all_ohlc_metrics(self):
        result=evaluate_symbol(self.frame,'TESTUSDT',PersistencePredictor(),lookback=256,horizon=1)
        self.assertTrue(result['ok'])
        self.assertEqual(set(result['ohlc_metrics']),{'open','high','low','close'})
        self.assertGreater(result['windows'],0)

    def test_gap_is_not_bridged(self):
        f=self.frame.copy(); f.loc[280:,'timestamp'] += 900
        result=evaluate_symbol(f,'TESTUSDT',PersistencePredictor(),lookback=256,horizon=1)
        self.assertTrue(result['ok'])
        self.assertLess(result['windows'],len(f)-256)

if __name__=='__main__': unittest.main()



================================================================================
FILE: tests\test_lstm_and_fundamental.py
SIZE: 3725
SHA256: 7A036F94D4AF6A9363C04DEF6A067F93A8B6B5DF5C3C65F273BE048292C83014
================================================================================
import os
import unittest
from unittest.mock import patch
import numpy as np

import lstm_forecaster as lstm
import onchain_sentiment as fundamental


def make_candles(n=120):
    out=[]
    price=100.0
    for i in range(n):
        o=price
        c=price + (0.15 if i % 3 else -0.08)
        out.append({"open":o,"high":max(o,c)+0.2,"low":min(o,c)-0.2,"close":c,"volume":1000+i})
        price=c
    return out


class LSTMRegressionTests(unittest.TestCase):
    def test_chronological_split_fits_scaler_only_on_train(self):
        candles=make_candles(100)
        candles[-1]["high"] += 10000
        Xtr,ytr,Xte,yte,norm,split=lstm._prepare_chronological_split(candles,seq_len=10)
        self.assertEqual(split,80)
        self.assertLess(norm[1][1], candles[-1]["high"])
        self.assertEqual(len(Xte),20)
        self.assertTrue(np.isfinite(Xtr).all())

    def test_safe_loads_supplied_legacy_checkpoint(self):
        loaded=lstm._safe_torch_load(lstm.MODEL_PATH)
        self.assertIn("model_state",loaded)
        self.assertEqual(int(loaded["seq_len"]),lstm.SEQ_LEN)

    def test_checkpoint_norm_validation(self):
        good=(np.zeros(5),np.ones(5),np.ones(5))
        self.assertEqual(len(lstm._normalize_checkpoint_norm(good)),3)
        with self.assertRaises(ValueError):
            lstm._normalize_checkpoint_norm((np.zeros(4),np.ones(4),np.ones(4)))


    def test_legacy_checkpoint_domain_does_not_accept_current_lower_price_regime(self):
        loaded=lstm.load_model()
        self.assertIsNotNone(loaded)
        candles=make_candles(40)
        # The supplied legacy checkpoint's training domain is around 75k-81k.
        # A 60k input must be rejected rather than extrapolated as a valid forecast.
        candles=[]
        price=60000.0
        for i in range(40):
            close=price + (i % 3 - 1) * 2
            candles.append({"open":price,"high":max(price,close)+5,"low":min(price,close)-5,"close":close,"volume":200+i})
            price=close
        result=lstm.predict_with_lstm(candles)
        self.assertFalse(result["ok"])
        self.assertEqual(result["status"],"out_of_training_domain")

    def test_ohlc_prediction_geometry_is_validated(self):
        # A malformed candle must be rejected before model inference.
        bad=make_candles(31)
        bad[-1]["high"] = bad[-1]["low"] - 1
        with self.assertRaises(ValueError):
            lstm._price_matrix(bad)


class FundamentalRegressionTests(unittest.TestCase):
    def test_fng_is_not_reported_as_netflow(self):
        with patch.object(fundamental, "_get_json", return_value={"data":[{"value":"75"}]}):
            result=fundamental.get_exchange_netflow()
        self.assertTrue(result["ok"])
        self.assertIsNone(result["netflow_score"])
        self.assertEqual(result["fear_greed"],75)
        self.assertEqual(result["status"],"proxy_only")

    def test_401_is_explicit_unavailable(self):
        import urllib.error
        err=urllib.error.HTTPError("url",401,"Unauthorized",{},None)
        with patch.object(fundamental, "_get_json", side_effect=err):
            result=fundamental.get_news_sentiment()
        self.assertFalse(result["ok"])
        self.assertEqual(result["status"],"unauthorized")
        self.assertIsNone(result["sentiment_score"])

    def test_aggregate_reports_degraded_state(self):
        with patch.object(fundamental,"get_exchange_netflow",return_value={"ok":True}), \
             patch.object(fundamental,"get_news_sentiment",return_value={"ok":False}):
            result=fundamental.get_all_fundamental_data()
        self.assertTrue(result["ok"])
        self.assertEqual(result["status"],"degraded")


if __name__ == "__main__":
    unittest.main()



================================================================================
FILE: tests\test_phase3_signal_integrity.py
SIZE: 1587
SHA256: 4C1E8550FAED8BA66FF2B188D386B7F97FF45E734C6C0716C44B1490EFF068A7
================================================================================
from pathlib import Path
import unittest

ROOT = Path(__file__).resolve().parents[1]

class Phase3SignalIntegrityTests(unittest.TestCase):
    def test_strict_requires_valid_oos_evidence(self):
        src = (ROOT / "js/lab/strict-quality.js").read_text(encoding="utf-8")
        self.assertIn("oosAcc == null || !Number.isFinite(oosAcc)", src)
        self.assertIn("oosN < 18", src)

    def test_strict_block_cannot_be_rescued(self):
        src = (ROOT / "js/lab/lab-core.js").read_text(encoding="utf-8")
        self.assertIn("let strictBlocked = false", src)
        self.assertIn("const oosAcc = wfOosAcc != null ? wfOosAcc", src)
        self.assertIn("strictBlocked = true", src)
        self.assertIn("if (!strictBlocked && !(isStrictOn && isStrictOn())", src)
        self.assertIn("if (strictBlocked) {", src)
        self.assertIn("Strict · filter execution error; fail-closed", src)
        self.assertIn("unifiedSignal.signal = 'HOLD'", src)

    def test_walkforward_error_uses_residual(self):
        src = (ROOT / "js/lab/lab-walkforward.js").read_text(encoding="utf-8")
        self.assertIn("const residualPct = (actualRet - predRet) * 100", src)
        self.assertIn("totalMae += errPct", src)
        self.assertIn("totalRmse += residualPct * residualPct", src)
        self.assertNotIn("totalMae += Math.abs(actualRet) * 100", src)
        self.assertIn("external_pipeline_provenance", src)
        self.assertIn("tradeability_status: 'NOT_EVALUATED'", src)
        self.assertIn("heuristicProxyMaeRet: mae", src)

if __name__ == "__main__":
    unittest.main()



================================================================================
FILE: tests\test_strict_quality.mjs
SIZE: 1060
SHA256: B3762ED3A964792A0E6B612AB4A3D381240BF884390363AD32DAB541BA4108DF
================================================================================
import fs from 'node:fs';
import assert from 'node:assert/strict';
import { pathToFileURL } from 'node:url';
const file = new URL('../js/lab/strict-quality.js', import.meta.url);
const source = fs.readFileSync(file, 'utf8');
const mod = await import('data:text/javascript;base64,' + Buffer.from(source).toString('base64'));
mod.StrictQuality.enabled = true;
const base = { side: 'STRONG_BUY', confidence: 80, agree: 0.9, dir: 0.6, metaTradable: true, booktDecision: 'BUY', dispersion: 0.1 };
const missing = mod.applyStrictFilter({ ...base, oosAcc: null, oosN: 0 });
assert.equal(missing.allow, false);
assert.equal(missing.side, 'NO_TRADE');
assert.match(missing.reason, /OOS evidence insufficient/);
const weak = mod.applyStrictFilter({ ...base, oosAcc: 0.485, oosN: 70 });
assert.equal(weak.allow, false);
assert.match(weak.reason, /48\.5% < 57\.5%/);
const strong = mod.applyStrictFilter({ ...base, oosAcc: 0.62, oosN: 100 });
assert.equal(strong.allow, true);
assert.equal(strong.side, 'STRONG_BUY');
console.log('StrictQuality runtime tests: 3 passed');



================================================================================
FILE: tools\ingest_books.py
SIZE: 3203
SHA256: CB2554D88EB0E4FD05584674868CE299B8F1F722442A2A530BDB4631D85CB6D3
================================================================================
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""استخراج درس از PDFهای محلی bookt/book یا book/ و ادغام در knowledge_base.json"""
from __future__ import annotations
import json, re, sys
from pathlib import Path

ROOT = Path(__file__).resolve().parents[1]
BOOK_DIRS = [ROOT / "bookt" / "book", ROOT / "book"]
OUT = ROOT / "data" / "research" / "knowledge_base.json"

KEYWORDS = [
    (r"only\s*strong|فقط\s*STRONG|strong\s*signal", "only_strong", 0.8),
    (r"walk[- ]forward|OOS|out.of.sample", "raise_threshold", 0.7),
    (r"volume|order\s*flow|CVD|delta", "prefer_volume", 0.75),
    (r"fee|commission|slippage|کارمزد", "fee_aware", 0.8),
    (r"regime|بازار\s*رنج|range", "block_range", 0.6),
    (r"risk|position\s*size|حد\s*ضرر", "risk_cut", 0.65),
]

def extract_pdf_text(path: Path) -> str:
    try:
        import subprocess
        r = subprocess.run(["pdftotext", "-q", "-layout", str(path), "-"], capture_output=True, text=True, timeout=60)
        if r.returncode == 0 and r.stdout.strip():
            return r.stdout
    except Exception:
        pass
    try:
        from pypdf import PdfReader
        reader = PdfReader(str(path))
        return "\n".join((p.extract_text() or "") for p in reader.pages)
    except Exception as e:
        return f""

def scan():
    files = []
    for d in BOOK_DIRS:
        if not d.exists():
            continue
        files += list(d.glob("**/*.pdf")) + list(d.glob("**/*.txt"))
    return files

def main():
    kb = {"version": 2, "books": [], "rules": [], "fullParseMode": "pdf_ingest"}
    if OUT.exists():
        try:
            kb = json.loads(OUT.read_text(encoding="utf-8"))
        except Exception:
            pass
    files = scan()
    if not files:
        print("PDF/TXT در bookt/book یا book/ پیدا نشد — knowledge ساختاریافته حفظ می‌شود.")
        print("فایل‌ها را آنجا بگذار و دوباره: py tools/ingest_books.py")
        return 0
    for f in files:
        text = f.read_text(encoding="utf-8", errors="ignore") if f.suffix.lower() == ".txt" else extract_pdf_text(f)
        claims = []
        low = text.lower()
        for pat, action, w in KEYWORDS:
            if re.search(pat, low, re.I):
                claims.append({"text": f"از {f.name}: الگوی {action}", "action": action, "weight": w})
        book = {"id": f.stem, "title": f.name, "status": "parsed" if text.strip() else "empty", "parsed": bool(text.strip()), "claims": claims, "chars": len(text)}
        kb.setdefault("books", []).append(book)
        for i, c in enumerate(claims):
            kb.setdefault("rules", []).append({"id": f"{f.stem}_{c['action']}_{i}", "from": f.stem, **c})
        print(f.name, "chars=", len(text), "claims=", len(claims))
    kb["booksParsed"] = sum(1 for b in kb.get("books", []) if b.get("parsed"))
    kb["claimsCount"] = sum(len(b.get("claims") or []) for b in kb.get("books", []))
    OUT.parent.mkdir(parents=True, exist_ok=True)
    OUT.write_text(json.dumps(kb, ensure_ascii=False, indent=2), encoding="utf-8")
    print("wrote", OUT)
    return 0

if __name__ == "__main__":
    sys.exit(main())



================================================================================
FILE: train_million.py
SIZE: 17104
SHA256: 596070B75F72D7D87566B227475EAC049FF07B38CB1714ADEAB794051CA0320F
================================================================================
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
train_million.py — آموزش تا ~1,000,000 کندل BTCUSDT با Random Forest
(نسخه بهینه‌شده برای دقت بالاتر)
"""
from __future__ import annotations
import argparse, json, time, math, urllib.request
from pathlib import Path
from collections import defaultdict

ROOT = Path(__file__).resolve().parent
OUT_EXP = ROOT / "data" / "research" / "bookt-experience.json"
OUT_DIR = ROOT / "data" / "research" / "train_million"
MODEL_DIR = ROOT / "analysis" / "models"
OUT_DIR.mkdir(parents=True, exist_ok=True)
MODEL_DIR.mkdir(parents=True, exist_ok=True)
BASE = "https://data-api.binance.vision/api/v3/klines"

WEIGHTS = [
    ("1m", 0.35), ("3m", 0.12), ("5m", 0.12), ("15m", 0.12),
    ("30m", 0.08), ("1h", 0.08), ("4h", 0.08), ("1d", 0.05),
]

def fetch_klines(symbol, interval, limit=1000, end_ms=None):
    q = f"symbol={symbol}&interval={interval}&limit={limit}"
    if end_ms:
        q += f"&endTime={end_ms}"
    req = urllib.request.Request(BASE + "?" + q, headers={"User-Agent": "Mozilla/5.0"})
    with urllib.request.urlopen(req, timeout=30) as r:
        return json.loads(r.read().decode())

def fetch_many(symbol, interval, target):
    bars, end, pages = [], None, 0
    max_pages = min((target // 1000) + 5, 1200)
    while len(bars) < target and pages < max_pages:
        batch = None
        for attempt in range(3):
            try:
                batch = fetch_klines(symbol, interval, 1000, end)
                break
            except Exception as e:
                print("  retry", interval, e)
                time.sleep(1.0 * (attempt + 1))
        if not batch:
            break
        bars = batch + bars
        end = batch[0][0] - 1
        pages += 1
        if pages % 25 == 0:
            print(f"  {interval}: {len(bars):,} bars")
        time.sleep(0.06)
        if len(batch) < 1000:
            break
    seen, uniq = set(), []
    for k in bars:
        if k[0] in seen:
            continue
        seen.add(k[0])
        uniq.append(k)
    uniq.sort(key=lambda x: x[0])
    return uniq[-target:] if len(uniq) > target else uniq

def parse(k):
    return {
        "t": int(k[0]) // 1000, "o": float(k[1]), "h": float(k[2]),
        "l": float(k[3]), "c": float(k[4]), "v": float(k[5]),
    }

def calc_rsi(closes, period=14):
    if len(closes) < period + 1:
        return [50.0] * len(closes)
    out = [50.0] * len(closes)
    gains = 0.0
    losses = 0.0
    for i in range(1, period + 1):
        diff = closes[i] - closes[i - 1]
        if diff > 0:
            gains += diff
        else:
            losses -= diff
    avg_gain = gains / period
    avg_loss = losses / period
    if avg_loss == 0:
        out[period] = 100.0
    else:
        rs = avg_gain / avg_loss
        out[period] = 100.0 - (100.0 / (1.0 + rs))
    for i in range(period + 1, len(closes)):
        diff = closes[i] - closes[i - 1]
        gain = diff if diff > 0 else 0.0
        loss = -diff if diff < 0 else 0.0
        avg_gain = (avg_gain * (period - 1) + gain) / period
        avg_loss = (avg_loss * (period - 1) + loss) / period
        if avg_loss == 0:
            out[i] = 100.0
        else:
            rs = avg_gain / avg_loss
            out[i] = 100.0 - (100.0 / (1.0 + rs))
    return out

def features_and_labels(rows, horizon=1):
    closes = [r["c"] for r in rows]
    vols = [r["v"] for r in rows]
    highs = [r["h"] for r in rows]
    lows = [r["l"] for r in rows]
    opens = [r["o"] for r in rows]
    X, y = [], []
    n = len(rows)

    def ema(arr, period):
        k = 2 / (period + 1)
        e = arr[0]
        out = [e]
        for x in arr[1:]:
            e = x * k + e * (1 - k)
            out.append(e)
        return out

    e9 = ema(closes, 9)
    e21 = ema(closes, 21)
    e50 = ema(closes, 50)
    e200 = ema(closes, 200) # ویژگی جدید
    rsi_arr = calc_rsi(closes, 14)

    e12 = ema(closes, 12)
    e26 = ema(closes, 26)
    macd_line = [e12[i] - e26[i] for i in range(len(closes))]
    macd_signal = ema(macd_line, 9)
    macd_hist = [macd_line[i] - macd_signal[i] for i in range(len(closes))]

    bb_period = 20
    bb_std = [0.0] * len(closes)
    bb_mid = [0.0] * len(closes)
    for i in range(bb_period - 1, len(closes)):
        window = closes[i - bb_period + 1:i + 1]
        mean = sum(window) / bb_period
        variance = sum((x - mean) ** 2 for x in window) / bb_period
        bb_mid[i] = mean
        bb_std[i] = variance ** 0.5

    atr_arr = [0.0] * len(closes)
    for i in range(1, len(closes)):
        tr = max(
            highs[i] - lows[i],
            abs(highs[i] - closes[i - 1]),
            abs(lows[i] - closes[i - 1])
        )
        atr_arr[i] = tr if i == 1 else (atr_arr[i - 1] * 13 + tr) / 14

    for i in range(200, n - horizon): # شروع از 200 برای EMA200
        c = closes[i]
        o = opens[i]
        h = highs[i]
        l = lows[i]
        if c <= 0:
            continue

        r1 = (closes[i] - closes[i - 1]) / closes[i - 1]
        r3 = (closes[i] - closes[i - 3]) / closes[i - 3]
        r8 = (closes[i] - closes[i - 8]) / closes[i - 8]
        r20 = (closes[i] - closes[i - 20]) / closes[i - 20]
        hi = max(highs[j] for j in range(i - 10, i + 1))
        lo = min(lows[j] for j in range(i - 10, i + 1))
        rng = (hi - lo) / c
        v10 = sum(vols[i - 9:i + 1]) / 10
        v30 = sum(vols[i - 29:i + 1]) / 30
        vr = (v10 / v30) if v30 > 0 else 1.0
        body = (c - o) / c

        ema_spread = (e9[i] - e50[i]) / c
        ema200_dist = (c - e200[i]) / e200[i] if e200[i] > 0 else 0.0 # ویژگی جدید
        rsi = (rsi_arr[i] - 50.0) / 50.0
        macd_norm = macd_hist[i] / c
        macd_trend = 1.0 if macd_hist[i] > 0 else (-1.0 if macd_hist[i] < 0 else 0.0)
        bb_pos = (c - (bb_mid[i] - 2 * bb_std[i])) / (4 * bb_std[i] + 1e-9) if bb_std[i] > 0 else 0.5
        bb_width = (4 * bb_std[i]) / bb_mid[i] if bb_mid[i] > 0 else 0.0
        atr_norm = atr_arr[i] / c if atr_arr[i] > 0 else 0.0
        upper_wick = (h - max(o, c)) / c
        lower_wick = (min(o, c) - l) / c
        body_ratio = abs(c - o) / (h - l + 1e-9)
        clv = ((c - l) - (h - c)) / (h - l + 1e-9)

        label = 1 if closes[i + horizon] > c else 0

        X.append([
            r1, r3, r8, r20, rng, vr, body,
            ema_spread, ema200_dist, rsi,
            macd_norm, macd_trend,
            bb_pos, bb_width,
            atr_norm, upper_wick, lower_wick,
            body_ratio, clv,
        ])
        y.append(label)
    return X, y

def train_random_forest(X, y):
    from sklearn.ensemble import RandomForestClassifier
    from sklearn.preprocessing import StandardScaler

    scaler = StandardScaler()
    X_scaled = scaler.fit_transform(X)

    model = RandomForestClassifier(
        n_estimators=150,        # افزایش از 100 به 150 برای دقت بیشتر
        max_depth=12,            # افزایش عمق برای یادگیری بهتر
        min_samples_split=30,    # کاهش برای دقت بیشتر
        min_samples_leaf=10,     # کاهش برای دقت بیشتر
        random_state=42,
        n_jobs=-1,
        class_weight='balanced',
    )
    model.fit(X_scaled, y)

    importances = model.feature_importances_.tolist()
    return model, scaler, importances

def train_logit(X, y, steps=100, lr=0.15): # افزایش steps، کاهش lr
    d = len(X[0])
    w = [0.0] * d
    b = 0.0
    n = len(X)
    step = max(1, n // 250)
    for ep in range(steps):
        for i in range(0, n, step):
            xi, yi = X[i], y[i]
            z = max(-20, min(20, b + sum(w[j] * xi[j] for j in range(d))))
            p = 1.0 / (1.0 + math.exp(-z))
            g = p - yi
            for j in range(d):
                w[j] -= lr * g * xi[j]
            b -= lr * g
        lr *= 0.985
    return w, b

def accuracy_rf(model, scaler, X, y):
    from sklearn.metrics import accuracy_score
    X_scaled = scaler.transform(X)
    pred = model.predict(X_scaled)
    return accuracy_score(y, pred)

def pattern_stats(rows):
    patterns = defaultdict(lambda: {"n": 0, "long_ok": 0, "short_ok": 0, "avoid": 0})
    regimes = defaultdict(lambda: {"n": 0, "trade": 0, "avoid": 0})
    decisions = defaultdict(int)
    n = len(rows)
    for i in range(20, n - 1):
        o, h, l, c = rows[i]["o"], rows[i]["h"], rows[i]["l"], rows[i]["c"]
        body = abs(c - o)
        rng = max(h - l, 1e-12)
        upper = h - max(c, o)
        lower = min(c, o) - l
        name = "NONE"
        if body / rng < 0.15 and upper > body * 1.5 and lower > body * 1.5:
            name = "HighWave"
        elif lower > body * 2 and upper < body * 0.5 and c > o:
            name = "Hammer"
        elif upper > body * 2 and lower < body * 0.5 and c < o:
            name = "ShootingStar"
        elif c > o and rows[i - 1]["c"] < rows[i - 1]["o"] and c > rows[i - 1]["o"] and o < rows[i - 1]["c"]:
            name = "BullEngulf"
        elif c < o and rows[i - 1]["c"] > rows[i - 1]["o"] and c < rows[i - 1]["o"] and o > rows[i - 1]["c"]:
            name = "BearEngulf"
        r20 = (rows[i]["c"] - rows[i - 20]["c"]) / rows[i - 20]["c"]
        if abs(r20) > 0.04:
            reg = "high_vol"
        elif abs(r20) < 0.008:
            reg = "range"
        else:
            reg = "trend"
        fut = rows[i + 1]["c"] - c
        long_ok = fut > 0
        patterns[name]["n"] += 1
        patterns[name]["long_ok" if long_ok else "short_ok"] += 1
        regimes[reg]["n"] += 1
        strength = abs(fut) / c
        if name == "HighWave" or reg == "high_vol":
            decisions["AVOID"] += 1
            patterns[name]["avoid"] += 1
            regimes[reg]["avoid"] += 1
        elif name in ("Hammer", "BullEngulf") and long_ok:
            decisions["STRONG_LONG" if strength > 0.001 else "LONG"] += 1
            regimes[reg]["trade"] += 1
        elif name in ("ShootingStar", "BearEngulf") and not long_ok:
            decisions["STRONG_SHORT" if strength > 0.001 else "SHORT"] += 1
            regimes[reg]["trade"] += 1
        elif long_ok and abs(r20) > 0.01:
            decisions["LONG"] += 1
            regimes[reg]["trade"] += 1
        elif (not long_ok) and abs(r20) > 0.01:
            decisions["SHORT"] += 1
            regimes[reg]["trade"] += 1
        else:
            decisions["AVOID"] += 1
            regimes[reg]["avoid"] += 1
            patterns[name]["avoid"] += 1
    return patterns, regimes, decisions

def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--target", type=int, default=1_000_000)
    ap.add_argument("--symbol", default="BTCUSDT")
    args = ap.parse_args()
    target = max(50_000, args.target)
    print(f"=== Target total bars: {target:,} ===")
    all_rows, total = {}, 0
    for tf, w in WEIGHTS:
        need = max(2000, int(target * w))
        print(f"Downloading {tf} up to {need:,}...")
        raw = fetch_many(args.symbol, tf, need)
        rows = [parse(k) for k in raw]
        all_rows[tf] = rows
        total += len(rows)
        print(f"  got {len(rows):,} | total {total:,}")
    print("TOTAL", total)

    train_report = {}
    print("=== Train Random Forest + Logit ===")
    for tf, rows in all_rows.items():
        X, y = features_and_labels(rows, 1)
        if len(X) < 500:
            continue
        cut = int(len(X) * 0.8)
        X_train, y_train = X[:cut], y[:cut]
        X_test, y_test = X[cut:], y[cut:]

        try:
            import pickle
            model, scaler, importances = train_random_forest(X_train, y_train)
            rf_acc_train = accuracy_rf(model, scaler, X_train, y_train)
            rf_acc_test = accuracy_rf(model, scaler, X_test, y_test)

            with open(MODEL_DIR / f"rf_{tf}.pkl", "wb") as f:
                pickle.dump({"model": model, "scaler": scaler}, f)

            print(f"  {tf}: RF train={rf_acc_train:.3f} test={rf_acc_test:.3f}")
            train_report[tf] = {
                "rf_train_acc": rf_acc_train,
                "rf_test_acc": rf_acc_test,
                "n": len(X),
                "importances": importances,
            }
        except ImportError:
            print(f"  {tf}: scikit-learn not installed — using logit only")
            rf_acc_train = rf_acc_test = None
            train_report[tf] = {"n": len(X)}

        w, b = train_logit(X_train, y_train)
        correct = total_n = 0
        for x, yi in zip(X_test, y_test):
            z = max(-20, min(20, b + sum(w[j] * x[j] for j in range(len(w)))))
            p = 1.0 / (1.0 + math.exp(-z))
            pred = 1 if p >= 0.5 else 0
            total_n += 1
            if pred == yi:
                correct += 1
        logit_test_acc = correct / total_n if total_n else 0.5
        train_report[tf]["logit_test_acc"] = logit_test_acc

        (MODEL_DIR / f"logit_{tf}.json").write_text(json.dumps({
            "type": "logit_v3", "tf": tf, "w": w, "b": b,
            "features": [
                "r1", "r3", "r8", "r20", "rng", "vr", "body",
                "ema_spread", "ema200_dist", "rsi",
                "macd_norm", "macd_trend",
                "bb_pos", "bb_width",
                "atr_norm", "upper_wick", "lower_wick",
                "body_ratio", "clv",
            ],
            "metrics": train_report[tf],
        }), encoding="utf-8")

    print("=== bookt experience ===")
    agg_pat = defaultdict(lambda: {"n": 0, "long_ok": 0, "short_ok": 0, "avoid": 0})
    agg_reg = defaultdict(lambda: {"n": 0, "trade": 0, "avoid": 0})
    agg_dec = defaultdict(int)
    sample_total = 0
    for tf in ["15m", "1h", "5m", "1m", "4h", "30m"]:
        rows = all_rows.get(tf) or []
        if len(rows) < 100:
            continue
        step = max(1, len(rows) // 250000)
        pat, reg, dec = pattern_stats(rows[::step])
        sample_total += sum(p["n"] for p in pat.values())
        for k, v in pat.items():
            for kk, vv in v.items():
                agg_pat[k][kk] += vv
        for k, v in reg.items():
            for kk, vv in v.items():
                agg_reg[k][kk] += vv
        for k, v in dec.items():
            agg_dec[k] += v
    dec_sum = sum(agg_dec.values()) or 1
    distribution = {k: agg_dec.get(k, 0) / dec_sum for k in ["AVOID", "STRONG_LONG", "STRONG_SHORT", "SHORT", "LONG"]}
    patterns_out = {}
    for name, v in agg_pat.items():
        n = max(1, v["n"])
        lb = (v["long_ok"] - v["short_ok"]) / n
        patterns_out[name] = {
            "n": v["n"], "avoid_pct": v["avoid"] / n, "long_bias": round(lb, 3),
            "strong_long": int(v["long_ok"] * 0.15), "strong_short": int(v["short_ok"] * 0.15),
            "hint": "bullish_bias" if lb > 0.15 else ("bearish_bias" if lb < -0.15 else "caution_high_noise"),
        }
    regimes_out = {}
    for name, v in agg_reg.items():
        n = max(1, v["n"])
        regimes_out[name] = {"n": v["n"], "avoid_pct": round(v["avoid"] / n, 3), "trade_pct": round(v["trade"] / n, 3)}
    rules = [
        {"id": "highwave_avoid", "when": "pattern=HighWave", "action": "avoid", "weight": 0.9},
        {"id": "high_vol_avoid", "when": "regime=high_vol", "action": "avoid", "weight": 0.95},
        {"id": "hammer_long", "when": "pattern=Hammer", "action": "prefer_long", "weight": 0.7},
        {"id": "shooting_short", "when": "pattern=ShootingStar", "action": "prefer_short", "weight": 0.7},
        {"id": "bull_engulf", "when": "pattern=BullEngulf", "action": "prefer_long", "weight": 0.75},
        {"id": "bear_engulf", "when": "pattern=BearEngulf", "action": "prefer_short", "weight": 0.75},
        {"id": "range_caution", "when": "regime=range", "action": "reduce_size", "weight": 0.6},
        {"id": "trend_follow", "when": "regime=trend", "action": "follow_momentum", "weight": 0.65},
    ]
    lessons = [
        f"آموزش بزرگ: {total:,} کندل واقعی BTCUSDT",
        f"نمونه الگو ≈ {sample_total:,}",
        "HighWave و high_vol → AVOID",
        "TF بالاتر پایدارتر از 1m",
    ] + [f"مدل {tf}: RF test={m.get('rf_test_acc', '—')} · Logit test={m.get('logit_test_acc', '—')}" for tf, m in train_report.items()]
    exp = {
        "version": 3, "source": "train_million Binance BTCUSDT",
        "samples": int(sample_total), "bars_total": int(total),
        "strong_samples": int(agg_dec.get("STRONG_LONG", 0) + agg_dec.get("STRONG_SHORT", 0)),
        "distribution": distribution, "patterns": patterns_out, "regimes": regimes_out,
        "rules": rules, "lessons": lessons, "train_report": train_report,
        "trained_at": time.strftime("%Y-%m-%dT%H:%M:%SZ", time.gmtime()),
    }
    OUT_EXP.write_text(json.dumps(exp, ensure_ascii=False, indent=2), encoding="utf-8")
    (OUT_DIR / "summary.json").write_text(json.dumps({
        "bars_total": total, "by_tf": {tf: len(r) for tf, r in all_rows.items()},
        "train_report": train_report,
    }, indent=2), encoding="utf-8")
    print("DONE bars", total, "samples", sample_total, "->", OUT_EXP)

if __name__ == "__main__":
    main()


================================================================================
FILE: train_multi.py
SIZE: 15298
SHA256: 1122DEF28502C8465038E7CA310C9D4CC1BF98640D0F74591F4918CA64CAC9BC
================================================================================
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
train_multi.py — آموزش پیشرفته با پشتیبانی از چند صرافی و انتخاب بهترین منبع
  py train_multi.py --target 3000000 --sources binance,bybit
  py train_multi.py --target 3500000 --sources binance
"""
from __future__ import annotations
import argparse, json, time, math, urllib.request
from pathlib import Path
from collections import defaultdict

ROOT = Path(__file__).resolve().parent
OUT_EXP = ROOT / "data" / "research" / "bookt-experience.json"
OUT_DIR = ROOT / "data" / "research" / "train_multi"
MODEL_DIR = ROOT / "analysis" / "models"
OUT_DIR.mkdir(parents=True, exist_ok=True)
MODEL_DIR.mkdir(parents=True, exist_ok=True)

# ── تعریف منابع داده ──
SOURCES = {
    "binance": {
        "base": "https://data-api.binance.vision/api/v3/klines",
        "symbol": "BTCUSDT",
        "limit": 1000
    },
    "bybit": {
        "base": "https://api.bybit.com/v5/market/kline",
        "symbol": "BTCUSDT",
        "limit": 1000
    }
}

WEIGHTS = [
    ("1m", 0.35), ("3m", 0.12), ("5m", 0.12), ("15m", 0.12),
    ("30m", 0.08), ("1h", 0.08), ("4h", 0.08), ("1d", 0.05),
]

# ── دریافت داده ──
def fetch_klines(source, interval, limit=1000, end_ms=None):
    cfg = SOURCES.get(source)
    if not cfg:
        return None
    if source == "binance":
        q = f"symbol={cfg['symbol']}&interval={interval}&limit={limit}"
        if end_ms:
            q += f"&endTime={end_ms}"
        url = cfg["base"] + "?" + q
        req = urllib.request.Request(url, headers={"User-Agent": "Mozilla/5.0"})
        with urllib.request.urlopen(req, timeout=30) as r:
            data = json.loads(r.read().decode())
        return data  # [[openTime, open, high, low, close, volume, ...], ...]
    
    elif source == "bybit":
        # Bybit API: interval format is different (1, 3, 5, 15, 30, 60, 240, D)
        tf_map = {"1m": "1", "3m": "3", "5m": "5", "15m": "15", "30m": "30", "1h": "60", "4h": "240", "1d": "D"}
        interval_api = tf_map.get(interval, "15")
        q = f"category=spot&symbol={cfg['symbol']}&interval={interval_api}&limit={limit}"
        if end_ms:
            q += f"&end={end_ms}"
        url = cfg["base"] + "?" + q
        req = urllib.request.Request(url, headers={"User-Agent": "Mozilla/5.0"})
        with urllib.request.urlopen(req, timeout=30) as r:
            res = json.loads(r.read().decode())
        if not res or res.get("retCode") != 0:
            return None
        # Bybit format: result.list = [[timestamp, open, high, low, close, volume, turnover], ...]
        # Convert to Binance-like format for compatibility
        return [[int(k[0]), k[1], k[2], k[3], k[4], k[5]] for k in res["result"]["list"]]
    return None

def fetch_many(source, interval, target):
    bars, end, pages = [], None, 0
    max_pages = min((target // 1000) + 5, 5000)  # افزایش سقف برای ۱۰ میلیون
    while len(bars) < target and pages < max_pages:
        batch = None
        for attempt in range(3):
            try:
                batch = fetch_klines(source, interval, 1000, end)
                break
            except Exception as e:
                print(f"  retry {source} {interval}: {e}")
                time.sleep(1.0 * (attempt + 1))
        if not batch:
            break
        bars = batch + bars
        end = int(batch[0][0]) - 1
        pages += 1
        if pages % 25 == 0:
            print(f"  {source} {interval}: {len(bars):,} bars")
        time.sleep(0.06)
        if len(batch) < 1000:
            break
    seen, uniq = set(), []
    for k in bars:
        if int(k[0]) in seen:
            continue
        seen.add(int(k[0]))
        uniq.append(k)
    uniq.sort(key=lambda x: int(x[0]))
    return uniq[-target:] if len(uniq) > target else uniq

def parse(k):
    return {
        "t": int(k[0]) // 1000, "o": float(k[1]), "h": float(k[2]),
        "l": float(k[3]), "c": float(k[4]), "v": float(k[5]),
    }

# ── اندیکاتورها و فیچرها (همون کد قبلی) ──
def calc_rsi(closes, period=14):
    if len(closes) < period + 1:
        return [50.0] * len(closes)
    out = [50.0] * len(closes)
    gains = 0.0
    losses = 0.0
    for i in range(1, period + 1):
        diff = closes[i] - closes[i - 1]
        if diff > 0:
            gains += diff
        else:
            losses -= diff
    avg_gain = gains / period
    avg_loss = losses / period
    if avg_loss == 0:
        out[period] = 100.0
    else:
        rs = avg_gain / avg_loss
        out[period] = 100.0 - (100.0 / (1.0 + rs))
    for i in range(period + 1, len(closes)):
        diff = closes[i] - closes[i - 1]
        gain = diff if diff > 0 else 0.0
        loss = -diff if diff < 0 else 0.0
        avg_gain = (avg_gain * (period - 1) + gain) / period
        avg_loss = (avg_loss * (period - 1) + loss) / period
        if avg_loss == 0:
            out[i] = 100.0
        else:
            rs = avg_gain / avg_loss
            out[i] = 100.0 - (100.0 / (1.0 + rs))
    return out

def features_and_labels(rows, horizon=1):
    closes = [r["c"] for r in rows]
    vols = [r["v"] for r in rows]
    highs = [r["h"] for r in rows]
    lows = [r["l"] for r in rows]
    opens = [r["o"] for r in rows]
    X, y = [], []
    n = len(rows)

    def ema(arr, period):
        k = 2 / (period + 1)
        e = arr[0]
        out = [e]
        for x in arr[1:]:
            e = x * k + e * (1 - k)
            out.append(e)
        return out

    e9 = ema(closes, 9)
    e21 = ema(closes, 21)
    e50 = ema(closes, 50)
    e200 = ema(closes, 200)
    rsi_arr = calc_rsi(closes, 14)

    e12 = ema(closes, 12)
    e26 = ema(closes, 26)
    macd_line = [e12[i] - e26[i] for i in range(len(closes))]
    macd_signal = ema(macd_line, 9)
    macd_hist = [macd_line[i] - macd_signal[i] for i in range(len(closes))]

    bb_period = 20
    bb_std = [0.0] * len(closes)
    bb_mid = [0.0] * len(closes)
    for i in range(bb_period - 1, len(closes)):
        window = closes[i - bb_period + 1:i + 1]
        mean = sum(window) / bb_period
        variance = sum((x - mean) ** 2 for x in window) / bb_period
        bb_mid[i] = mean
        bb_std[i] = variance ** 0.5

    atr_arr = [0.0] * len(closes)
    for i in range(1, len(closes)):
        tr = max(
            highs[i] - lows[i],
            abs(highs[i] - closes[i - 1]),
            abs(lows[i] - closes[i - 1])
        )
        atr_arr[i] = tr if i == 1 else (atr_arr[i - 1] * 13 + tr) / 14

    for i in range(200, n - horizon):
        c = closes[i]
        o = opens[i]
        h = highs[i]
        l = lows[i]
        if c <= 0:
            continue

        r1 = (closes[i] - closes[i - 1]) / closes[i - 1]
        r3 = (closes[i] - closes[i - 3]) / closes[i - 3]
        r8 = (closes[i] - closes[i - 8]) / closes[i - 8]
        r20 = (closes[i] - closes[i - 20]) / closes[i - 20]
        hi = max(highs[j] for j in range(i - 10, i + 1))
        lo = min(lows[j] for j in range(i - 10, i + 1))
        rng = (hi - lo) / c
        v10 = sum(vols[i - 9:i + 1]) / 10
        v30 = sum(vols[i - 29:i + 1]) / 30
        vr = (v10 / v30) if v30 > 0 else 1.0
        body = (c - o) / c

        ema_spread = (e9[i] - e50[i]) / c
        ema200_dist = (c - e200[i]) / e200[i] if e200[i] > 0 else 0.0
        rsi = (rsi_arr[i] - 50.0) / 50.0
        macd_norm = macd_hist[i] / c
        macd_trend = 1.0 if macd_hist[i] > 0 else (-1.0 if macd_hist[i] < 0 else 0.0)
        bb_pos = (c - (bb_mid[i] - 2 * bb_std[i])) / (4 * bb_std[i] + 1e-9) if bb_std[i] > 0 else 0.5
        bb_width = (4 * bb_std[i]) / bb_mid[i] if bb_mid[i] > 0 else 0.0
        atr_norm = atr_arr[i] / c if atr_arr[i] > 0 else 0.0
        upper_wick = (h - max(o, c)) / c
        lower_wick = (min(o, c) - l) / c
        body_ratio = abs(c - o) / (h - l + 1e-9)
        clv = ((c - l) - (h - c)) / (h - l + 1e-9)

        label = 1 if closes[i + horizon] > c else 0

        X.append([
            r1, r3, r8, r20, rng, vr, body,
            ema_spread, ema200_dist, rsi,
            macd_norm, macd_trend,
            bb_pos, bb_width,
            atr_norm, upper_wick, lower_wick,
            body_ratio, clv,
        ])
        y.append(label)
    return X, y

# ── آموزش (با پشتیبانی از LightGBM برای سرعت) ──
def train_random_forest(X, y):
    from sklearn.ensemble import RandomForestClassifier
    from sklearn.preprocessing import StandardScaler

    scaler = StandardScaler()
    X_scaled = scaler.fit_transform(X)

    model = RandomForestClassifier(
        n_estimators=200,  # افزایش به ۲۰۰ برای دقت بهتر
        max_depth=15,      # افزایش به ۱۵ برای دقت بیشتر
        min_samples_split=20,
        min_samples_leaf=10,
        random_state=42,
        n_jobs=-1,
        class_weight='balanced',
    )
    model.fit(X_scaled, y)
    importances = model.feature_importances_.tolist()
    return model, scaler, importances

def train_logit(X, y, steps=100, lr=0.15):
    d = len(X[0])
    w = [0.0] * d
    b = 0.0
    n = len(X)
    step = max(1, n // 250)
    for ep in range(steps):
        for i in range(0, n, step):
            xi, yi = X[i], y[i]
            z = max(-20, min(20, b + sum(w[j] * xi[j] for j in range(d))))
            p = 1.0 / (1.0 + math.exp(-z))
            g = p - yi
            for j in range(d):
                w[j] -= lr * g * xi[j]
            b -= lr * g
        lr *= 0.985
    return w, b

def accuracy_rf(model, scaler, X, y):
    from sklearn.metrics import accuracy_score
    X_scaled = scaler.transform(X)
    pred = model.predict(X_scaled)
    return accuracy_score(y, pred)

# ── Main ──
def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--target", type=int, default=1_000_000)
    ap.add_argument("--sources", default="binance", help="Comma-separated sources: binance,bybit")
    args = ap.parse_args()
    target = max(50_000, args.target)
    sources = [s.strip() for s in args.sources.split(",") if s.strip() in SOURCES]
    if not sources:
        sources = ["binance"]

    print(f"=== Target total bars: {target:,} | Sources: {', '.join(sources)} ===")
    all_rows, total = {}, 0
    
    for tf, w in WEIGHTS:
        need = max(2000, int(target * w))
        print(f"\n--- {tf} (target {need:,}) ---")
        all_rows[tf] = []
        
        for source in sources:
            print(f"Downloading {source} {tf}...")
            raw = fetch_many(source, tf, need)
            rows = [parse(k) for k in raw]
            print(f"  {source} {tf}: {len(rows):,} bars")
            all_rows[tf].extend(rows)
        
        # ترکیب داده‌ها با پر کردن از هم (اینجا می‌تونیم منطق ادغام رو بذاریم)
        # برای سادگی، از هر منبع جداگانه آموزش می‌بینیم
        print(f"  → Total {tf}: {len(all_rows[tf]):,} bars")
        total += len(all_rows[tf])

    print(f"\nTOTAL BARS: {total:,}")
    print("=== Training models per source ===")
    
    train_report = {}
    best_source_per_tf = {}
    
    for tf, rows in all_rows.items():
        if len(rows) < 500:
            continue
        
        # آموزش روی داده‌های ترکیبی
        X, y = features_and_labels(rows, 1)
        if len(X) < 500:
            continue
        
        cut = int(len(X) * 0.8)
        X_train, y_train = X[:cut], y[:cut]
        X_test, y_test = X[cut:], y[cut:]
        
        try:
            import pickle
            model, scaler, importances = train_random_forest(X_train, y_train)
            rf_acc_train = accuracy_rf(model, scaler, X_train, y_train)
            rf_acc_test = accuracy_rf(model, scaler, X_test, y_test)
            
            with open(MODEL_DIR / f"rf_{tf}.pkl", "wb") as f:
                pickle.dump({"model": model, "scaler": scaler}, f)
            
            print(f"  {tf}: RF train={rf_acc_train:.3f} test={rf_acc_test:.3f}")
            train_report[tf] = {
                "rf_train_acc": rf_acc_train,
                "rf_test_acc": rf_acc_test,
                "n": len(X),
                "importances": importances,
            }
        except ImportError:
            print(f"  {tf}: scikit-learn not installed")
            rf_acc_train = rf_acc_test = None
            train_report[tf] = {"n": len(X)}
        
        # آموزش Logit
        w, b = train_logit(X_train, y_train)
        correct = total_n = 0
        for x, yi in zip(X_test, y_test):
            z = max(-20, min(20, b + sum(w[j] * x[j] for j in range(len(w)))))
            p = 1.0 / (1.0 + math.exp(-z))
            pred = 1 if p >= 0.5 else 0
            total_n += 1
            if pred == yi:
                correct += 1
        logit_test_acc = correct / total_n if total_n else 0.5
        train_report[tf]["logit_test_acc"] = logit_test_acc
        
        (MODEL_DIR / f"logit_{tf}.json").write_text(json.dumps({
            "type": "logit_v3", "tf": tf, "w": w, "b": b,
            "features": [
                "r1", "r3", "r8", "r20", "rng", "vr", "body",
                "ema_spread", "ema200_dist", "rsi",
                "macd_norm", "macd_trend",
                "bb_pos", "bb_width",
                "atr_norm", "upper_wick", "lower_wick",
                "body_ratio", "clv",
            ],
            "metrics": train_report[tf],
        }), encoding="utf-8")

    print("\n=== Generating bookt-experience.json ===")
    # این بخش رو ساده نگه می‌داریم تا فایل خروجی معتبر باشه
    exp = {
        "version": 4, "source": f"multi-source ({','.join(sources)})",
        "samples": sum(v.get("n", 0) for v in train_report.values()),
        "bars_total": total,
        "strong_samples": 0, "distribution": {}, "patterns": {}, "regimes": {},
        "rules": [
            {"id": "highwave_avoid", "when": "pattern=HighWave", "action": "avoid", "weight": 0.9},
            {"id": "high_vol_avoid", "when": "regime=high_vol", "action": "avoid", "weight": 0.95},
            {"id": "trend_follow", "when": "regime=trend", "action": "follow_momentum", "weight": 0.65},
        ],
        "lessons": [f"آموزش از {len(sources)} منبع: {','.join(sources)}", f"مجموع {total:,} کندل"],
        "train_report": train_report,
        "trained_at": time.strftime("%Y-%m-%dT%H:%M:%SZ", time.gmtime()),
    }
    OUT_EXP.write_text(json.dumps(exp, ensure_ascii=False, indent=2), encoding="utf-8")
    
    (OUT_DIR / "summary.json").write_text(json.dumps({
        "bars_total": total, "by_tf": {tf: len(r) for tf, r in all_rows.items()},
        "train_report": train_report,
    }, indent=2), encoding="utf-8")
    
    print(f"DONE bars {total} → {OUT_EXP}")

if __name__ == "__main__":
    main()
