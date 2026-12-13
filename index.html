<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>VibeTask - Mini CRM</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body {
            background: linear-gradient(135deg, #0f172a 0%, #1e1b4b 100%);
            color: #f8fafc;
            font-family: 'Inter', sans-serif;
            min-height: 100vh;
        }
        .glass {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
    </style>
</head>
<body class="p-4 md:p-8 flex justify-center">

    <div class="w-full max-w-2xl">
        <!-- Шапка -->
        <header class="flex justify-between items-center mb-8">
            <div>
                <h1 class="text-3xl font-bold bg-clip-text text-transparent bg-gradient-to-r from-blue-400 to-purple-500">VibeTask CRM</h1>
                <p class="text-gray-400 text-sm mt-1">Управление задачами и проектами</p>
            </div>
            <div class="glass px-4 py-2 rounded-lg text-sm">
                Всего задач: <span id="totalTasks" class="font-bold text-blue-400">0</span>
            </div>
        </header>

        <!-- Форма добавления -->
        <div class="glass p-2 rounded-xl flex gap-2 mb-6">
            <input type="text" id="taskInput" placeholder="Новая задача..." class="bg-transparent border-none outline-none flex-grow p-3 text-white placeholder-gray-400">
            <button onclick="addTask()" class="bg-blue-600 hover:bg-blue-500 transition-colors px-6 py-3 rounded-lg font-medium">Добавить</button>
        </div>

        <!-- Список задач -->
        <div id="taskList" class="space-y-3">
            <!-- Сюда будут добавляться задачи -->
        </div>
    </div>

    <script>
        // Загружаем задачи из локального хранилища или создаем пустой массив
        let tasks = JSON.parse(localStorage.getItem('vibeTasks')) || [];

        function updateUI() {
            const list = document.getElementById('taskList');
            const total = document.getElementById('totalTasks');
            list.innerHTML = '';
            
            if (tasks.length === 0) {
                list.innerHTML = '<p class="text-center text-gray-500 mt-10">Пока нет задач. Добавьте первую!</p>';
            }

            tasks.forEach((task, index) => {
                const div = document.createElement('div');
                div.className = `glass p-4 rounded-xl flex justify-between items-center transition-all ${task.completed ? 'opacity-50' : 'hover:bg-white/10'}`;
                
                div.innerHTML = `
                    <div class="flex items-center gap-3 cursor-pointer" onclick="toggleTask(${index})">
                        <div class="w-6 h-6 rounded-full border-2 flex items-center justify-center ${task.completed ? 'bg-green-500 border-green-500' : 'border-gray-400'}">
                            ${task.completed ? '<svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg>' : ''}
                        </div>
                        <span class="${task.completed ? 'line-through text-gray-500' : 'text-white'}">${task.text}</span>
                    </div>
                    <button onclick="deleteTask(${index})" class="text-red-400 hover:text-red-300 p-2">✕</button>
                `;
                list.appendChild(div);
            });

            total.innerText = tasks.length;
            // Сохраняем в LocalStorage
            localStorage.setItem('vibeTasks', JSON.stringify(tasks));
        }

        function addTask() {
            const input = document.getElementById('taskInput');
            const text = input.value.trim();
            if (text) {
                tasks.push({ text: text, completed: false });
                input.value = '';
                updateUI();
            }
        }

        function toggleTask(index) {
            tasks[index].completed = !tasks[index].completed;
            updateUI();
        }

        function deleteTask(index) {
            tasks.splice(index, 1);
            updateUI();
        }

        // Добавление по нажатию Enter
        document.getElementById('taskInput').addEventListener('keypress', function (e) {
            if (e.key === 'Enter') addTask();
        });

        // Инициализация
        updateUI();
    </script>
</body>
</html>