# management.github.io
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Management in Business | Interactive Infographic</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/3.9.1/chart.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;700;900&display=swap" rel="stylesheet">
    <style>
        /* Chosen Palette: Electric Learning */
        :root {
            --color-bg: #F3F4F6;
            --color-card: #FFFFFF;
            --color-primary: #2563EB; /* Electric Blue */
            --color-secondary: #F97316; /* Energetic Orange */
            --color-accent: #14B8A6; /* Teal */
            --color-text: #1F2937;
        }

        body { font-family: 'Outfit', sans-serif; background-color: var(--color-bg); color: var(--color-text); scroll-behavior: smooth; }
        
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
            height: 350px;
            max-height: 400px;
        }

        /* Maslow Pyramid CSS Construction */
        .pyramid-level {
            transition: all 0.3s ease;
            cursor: pointer;
            position: relative;
        }
        .pyramid-level:hover { transform: scale(1.05); z-index: 10; }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .ai-glow {
            box-shadow: 0 0 15px rgba(37, 99, 235, 0.3);
            border: 1px solid rgba(37, 99, 235, 0.2);
        }
    </style>
</head>
<body class="antialiased">

    <!-- HERO SECTION -->
    <header class="bg-blue-600 text-white py-16 px-4 text-center shadow-lg relative overflow-hidden">
        <div class="max-w-4xl mx-auto relative z-10">
            <h1 class="text-5xl md:text-7xl font-black mb-4 tracking-tight">MANAGEMENT</h1>
            <p class="text-xl md:text-2xl font-light text-blue-100 mb-8">The Science of Achieving Goals</p>
            <div class="flex flex-wrap justify-center gap-4 text-sm font-bold">
                <span class="bg-white text-blue-600 px-4 py-2 rounded-full shadow">PLANNING</span>
                <span class="bg-white text-blue-600 px-4 py-2 rounded-full shadow">ORGANIZING</span>
                <span class="bg-white text-blue-600 px-4 py-2 rounded-full shadow">LEADING</span>
                <span class="bg-white text-blue-600 px-4 py-2 rounded-full shadow">CONTROLLING</span>
            </div>
        </div>
        <div class="absolute top-0 left-1/2 transform -translate-x-1/2 -translate-y-1/2 w-[800px] h-[800px] bg-blue-500 rounded-full opacity-20 pointer-events-none"></div>
    </header>

    <main class="max-w-7xl mx-auto px-4 py-12 space-y-20">

        <!-- ✨ GEMINI FEATURE 1: AI CASE STUDY GENERATOR -->
        <section class="bg-gradient-to-br from-blue-50 to-indigo-50 rounded-3xl p-8 ai-glow">
            <div class="max-w-3xl mx-auto text-center mb-8">
                <h2 class="text-3xl font-bold text-gray-900 mb-2">✨ AI Management Challenge</h2>
                <p class="text-gray-600">Test your knowledge! Generate a real-world scenario and decide how a manager should act.</p>
            </div>
            
            <div class="bg-white rounded-2xl shadow-sm p-6 max-w-2xl mx-auto">
                <div id="case-study-box" class="min-h-[100px] mb-6 text-gray-700 italic border-l-4 border-blue-500 pl-4 py-2">
                    Click the button to generate a custom case study using Gemini AI...
                </div>
                
                <div class="flex flex-wrap gap-3 justify-center">
                    <button onclick="generateCaseStudy()" id="gen-btn" class="bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 px-6 rounded-xl transition flex items-center shadow-lg">
                        <span id="gen-text">Generate ✨ Case Study</span>
                    </button>
                    <button onclick="explainSolution()" id="solve-btn" class="hidden bg-teal-600 hover:bg-teal-700 text-white font-bold py-3 px-6 rounded-xl transition flex items-center shadow-lg">
                        Suggest ✨ Expert Solution
                    </button>
                </div>
                
                <div id="solution-box" class="hidden mt-6 p-4 bg-teal-50 rounded-xl text-sm text-teal-900 border border-teal-100">
                    <!-- Solution appears here -->
                </div>
            </div>
        </section>

        <!-- SECTION 1: THE CORE DEFINITION -->
        <section>
            <div class="max-w-3xl mx-auto text-center mb-10">
                <h2 class="text-3xl font-bold text-gray-900 mb-4 border-b-4 border-orange-500 inline-block pb-2">1. The Core Definition</h2>
                <p class="text-lg text-gray-600">Management is the process of achieving goals effectively and efficiently.</p>
            </div>

            <div class="grid md:grid-cols-2 gap-8 items-center">
                <div class="space-y-4">
                    <div class="bg-white p-6 rounded-xl shadow-md border-l-8 border-teal-500 hover:shadow-lg transition">
                        <h3 class="text-xl font-bold text-teal-700 mb-2">Effectiveness</h3>
                        <p class="text-gray-600 text-sm">"Doing the right things." Focusing on the end goal and achieving objectives.</p>
                    </div>
                    <div class="bg-white p-6 rounded-xl shadow-md border-l-8 border-orange-500 hover:shadow-lg transition">
                        <h3 class="text-xl font-bold text-orange-700 mb-2">Efficiency</h3>
                        <p class="text-gray-600 text-sm">"Doing things right." Minimizing waste, cost, and effort.</p>
                    </div>
                </div>

                <div class="bg-white p-6 rounded-xl shadow-md">
                    <h3 class="font-bold text-center mb-4 text-gray-800">The Manager's Matrix</h3>
                    <div class="grid grid-cols-2 gap-2 text-center text-xs h-64">
                        <div onclick="showMatrixDetail('high-eff-high-eff')" class="bg-green-100 p-2 rounded flex flex-col justify-center items-center cursor-pointer hover:bg-green-200 transition">
                            <span class="font-bold text-green-800 text-2xl mb-1">★</span>
                            <span class="font-bold text-green-900">Effective & Efficient</span>
                        </div>
                        <div onclick="showMatrixDetail('high-eff-low-eff')" class="bg-blue-100 p-2 rounded flex flex-col justify-center items-center cursor-pointer hover:bg-blue-200 transition">
                            <span class="font-bold text-blue-800 text-2xl mb-1">⚠️</span>
                            <span class="font-bold text-blue-900">Effective but Inefficient</span>
                        </div>
                        <div onclick="showMatrixDetail('low-eff-high-eff')" class="bg-orange-100 p-2 rounded flex flex-col justify-center items-center cursor-pointer hover:bg-orange-200 transition">
                            <span class="font-bold text-orange-800 text-2xl mb-1">🛑</span>
                            <span class="font-bold text-orange-900">Ineffective but Efficient</span>
                        </div>
                        <div onclick="showMatrixDetail('low-eff-low-eff')" class="bg-red-100 p-2 rounded flex flex-col justify-center items-center cursor-pointer hover:bg-red-200 transition">
                            <span class="font-bold text-red-800 text-2xl mb-1">☠️</span>
                            <span class="font-bold text-red-900">Ineffective & Inefficient</span>
                        </div>
                    </div>
                    <div id="matrix-text" class="mt-4 text-xs text-center text-gray-500 italic min-h-[20px]">Click a quadrant to see the outcome.</div>
                </div>
            </div>
        </section>

        <!-- SECTION 2: POLC -->
        <section>
            <div class="text-center mb-12">
                <h2 class="text-3xl font-bold text-gray-900 mb-4 border-b-4 border-teal-500 inline-block pb-2">2. The POLC Process</h2>
            </div>
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-gray-200">
                <div class="flex flex-col md:flex-row justify-between items-center relative gap-4">
                    <div class="bg-blue-50 p-4 rounded-xl border border-blue-200 w-full md:w-48 text-center hover:bg-blue-100 transition cursor-help" onclick="askGemini('Explain the step of Planning in management')">
                        <div class="text-2xl mb-2">🎯</div>
                        <div class="font-bold text-sm text-blue-900">Planning</div>
                        <div class="text-[10px] text-blue-600 mt-1">Ask ✨ Gemini</div>
                    </div>
                    <div class="bg-blue-50 p-4 rounded-xl border border-blue-200 w-full md:w-48 text-center hover:bg-blue-100 transition cursor-help" onclick="askGemini('Explain Organizing in business management')">
                        <div class="text-2xl mb-2">🔍</div>
                        <div class="font-bold text-sm text-blue-900">Organizing</div>
                        <div class="text-[10px] text-blue-600 mt-1">Ask ✨ Gemini</div>
                    </div>
                    <div class="bg-blue-50 p-4 rounded-xl border border-blue-200 w-full md:w-48 text-center hover:bg-blue-100 transition cursor-help" onclick="askGemini('What is the Leading function of management?')">
                        <div class="text-2xl mb-2">💡</div>
                        <div class="font-bold text-sm text-blue-900">Leading</div>
                        <div class="text-[10px] text-blue-600 mt-1">Ask ✨ Gemini</div>
                    </div>
                    <div class="bg-blue-50 p-4 rounded-xl border border-blue-200 w-full md:w-48 text-center hover:bg-blue-100 transition cursor-help" onclick="askGemini('Explain the Controlling function of management')">
                        <div class="text-2xl mb-2">✅</div>
                        <div class="font-bold text-sm text-blue-900">Controlling</div>
                        <div class="text-[10px] text-blue-600 mt-1">Ask ✨ Gemini</div>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 3: SKILLS -->
        <section class="bg-white rounded-3xl p-8 shadow-xl border border-gray-100">
            <div class="text-center mb-10">
                <h2 class="text-3xl font-bold text-gray-900 mb-4 border-b-4 border-indigo-500 inline-block pb-2">3. Managerial Skills Mix</h2>
            </div>
            <div class="grid lg:grid-cols-2 gap-12 items-center">
                <div class="chart-container">
                    <canvas id="skillsChart"></canvas>
                </div>
                <div class="space-y-4">
                    <div class="p-4 bg-gray-50 rounded-xl">
                        <h4 class="font-bold text-blue-600">Conceptual Skills</h4>
                        <p class="text-sm text-gray-600">Strategic thinking - vital for top management.</p>
                    </div>
                    <div class="p-4 bg-gray-50 rounded-xl">
                        <h4 class="font-bold text-orange-600">Human Skills</h4>
                        <p class="text-sm text-gray-600">Interpersonal communication - vital for all levels.</p>
                    </div>
                    <div class="p-4 bg-gray-50 rounded-xl">
                        <h4 class="font-bold text-teal-600">Technical Skills</h4>
                        <p class="text-sm text-gray-600">Practical expertise - vital for front-line managers.</p>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- ✨ GEMINI FEATURE 2: FLOATING STUDY ASSISTANT -->
    <div id="ai-assistant" class="fixed bottom-6 right-6 z-50">
        <div id="chat-window" class="hidden bg-white w-80 h-96 rounded-2xl shadow-2xl flex flex-col overflow-hidden mb-4 border border-blue-100">
            <div class="bg-blue-600 p-4 text-white flex justify-between items-center">
                <span class="font-bold flex items-center">✨ AI Study Buddy</span>
                <button onclick="toggleChat()" class="text-white hover:text-gray-200">✕</button>
            </div>
            <div id="chat-messages" class="flex-1 overflow-y-auto p-4 space-y-3 text-sm">
                <div class="bg-gray-100 p-2 rounded-lg text-gray-800">Hi! I'm Gemini. Ask me any question about Management or click a module above!</div>
            </div>
            <div class="p-3 border-t flex gap-2">
                <input type="text" id="chat-input" placeholder="Type your question..." class="flex-1 border rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500">
                <button onclick="sendChatMessage()" class="bg-blue-600 text-white px-3 py-2 rounded-lg text-sm font-bold">✨</button>
            </div>
        </div>
        <button onclick="toggleChat()" class="bg-blue-600 text-white w-14 h-14 rounded-full shadow-2xl flex items-center justify-center text-2xl hover:bg-blue-700 transition transform hover:scale-110">✨</button>
    </div>

    <footer class="bg-gray-900 text-white py-8 text-center">
        <p class="opacity-50 text-sm">A/L Business Studies Revision Infographic • Powered by Gemini AI</p>
    </footer>

    <script>
        const apiKey = ""; // Runtime provides the key

        // Helper for Gemini API with Backoff
        async function callGemini(prompt, systemPrompt = "You are a helpful Business Management expert for students.") {
            const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`;
            const payload = {
                contents: [{ parts: [{ text: prompt }] }],
                systemInstruction: { parts: [{ text: systemPrompt }] }
            };

            let delay = 1000;
            for (let i = 0; i < 5; i++) {
                try {
                    const response = await fetch(url, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });
                    const data = await response.json();
                    return data.candidates?.[0]?.content?.parts?.[0]?.text;
                } catch (err) {
                    if (i === 4) throw err;
                    await new Promise(r => setTimeout(r, delay));
                    delay *= 2;
                }
            }
        }

        // --- Case Study Logic ---
        let currentCase = "";
        async function generateCaseStudy() {
            const btn = document.getElementById('gen-btn');
            const box = document.getElementById('case-study-box');
            const solveBtn = document.getElementById('solve-btn');
            const solBox = document.getElementById('solution-box');
            
            btn.disabled = true;
            box.innerText = "Consulting Gemini experts for a scenario...";
            solBox.classList.add('hidden');
            solveBtn.classList.add('hidden');

            try {
                const prompt = "Generate a brief (3-4 sentence) business management scenario involving a problem with either Planning, Organizing, Leading, or Controlling. End with: 'What should the manager do?'";
                currentCase = await callGemini(prompt, "You are a professor creating exam questions for Business Studies.");
                box.innerText = currentCase;
                solveBtn.classList.remove('hidden');
            } catch (e) {
                box.innerText = "Error connecting to AI. Please check your connection.";
            } finally {
                btn.disabled = false;
            }
        }

        async function explainSolution() {
            const box = document.getElementById('solution-box');
            box.classList.remove('hidden');
            box.innerText = "Generating expert analysis...";
            
            try {
                const prompt = `Based on this case study: "${currentCase}", provide a 2-paragraph solution using standard management principles (POLC).`;
                const solution = await callGemini(prompt);
                box.innerText = solution;
            } catch (e) {
                box.innerText = "Could not generate solution.";
            }
        }

        // --- Chat Logic ---
        function toggleChat() {
            const win = document.getElementById('chat-window');
            win.classList.toggle('hidden');
        }

        async function sendChatMessage() {
            const input = document.getElementById('chat-input');
            const text = input.value.trim();
            if (!text) return;

            addMessage(text, 'user');
            input.value = "";
            
            const loadingId = addMessage('...', 'ai');
            try {
                const response = await callGemini(text);
                updateMessage(loadingId, response);
            } catch (e) {
                updateMessage(loadingId, "Sorry, I'm having trouble thinking right now.");
            }
        }

        function askGemini(topic) {
            document.getElementById('chat-window').classList.remove('hidden');
            addMessage(`Tell me about: ${topic}`, 'user');
            const loadingId = addMessage('...', 'ai');
            callGemini(topic).then(res => updateMessage(loadingId, res));
        }

        function addMessage(text, sender) {
            const box = document.getElementById('chat-messages');
            const div = document.createElement('div');
            const id = 'msg-' + Date.now();
            div.id = id;
            div.className = sender === 'user' ? 'bg-blue-100 p-2 rounded-lg text-blue-900 ml-4' : 'bg-gray-100 p-2 rounded-lg text-gray-800 mr-4';
            div.innerText = text;
            box.appendChild(div);
            box.scrollTop = box.scrollHeight;
            return id;
        }

        function updateMessage(id, text) {
            document.getElementById(id).innerText = text;
            const box = document.getElementById('chat-messages');
            box.scrollTop = box.scrollHeight;
        }

        // --- Standard UI Logic ---
        function showMatrixDetail(type) {
            const el = document.getElementById('matrix-text');
            const map = {
                'high-eff-high-eff': "Ideal: High quality, low waste.",
                'high-eff-low-eff': "Effective but Expensive.",
                'low-eff-high-eff': "Wrong goal, but done cheaply.",
                'low-eff-low-eff': "Total failure."
            };
            el.innerText = map[type];
        }

        document.addEventListener('DOMContentLoaded', function() {
            const ctx = document.getElementById('skillsChart').getContext('2d');
            new Chart(ctx, {
                type: 'bar',
                data: {
                    labels: ['Top Mgmt', 'Middle Mgmt', 'Lower Mgmt'],
                    datasets: [
                        { label: 'Conceptual', data: [50, 30, 10], backgroundColor: '#2563EB' },
                        { label: 'Human', data: [40, 40, 40], backgroundColor: '#F97316' },
                        { label: 'Technical', data: [10, 30, 50], backgroundColor: '#14B8A6' }
                    ]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    scales: { x: { stacked: true }, y: { stacked: true, max: 100 } },
                    plugins: { 
                        tooltip: { 
                            callbacks: { 
                                title: (items) => items[0].chart.data.labels[items[0].dataIndex] 
                            } 
                        } 
                    }
                }
            });
        });
    </script>
</body>
</html>
