// ==================== ЗАДАНИЕ 1 ====================
// 1. Написать функцию sayHello(), которая выводит в консоль «Hello» через 1 секунду.

function sayHello() {
    setTimeout(() => {
        console.log("Hello");
    }, 1000);
}

// ==================== ЗАДАНИЕ 2 ====================
// 2. Написать функцию sayMessage(message, delayMs), которая выводит любое сообщение 
// message через указанное количество миллисекунд delayMs.

function sayMessage(message, delayMs) {
    setTimeout(() => {
        console.log(message);
    }, delayMs);
}

// ==================== ЗАДАНИЕ 3 ====================
// 3. Написать функцию countDown(n), которая считает от числа n до 1 с интервалом 
// 1 секунда и выводит каждое число в консоль.

function countDown(n) {
    // Проверка на валидность входных данных
    if (typeof n !== 'number' || n < 1) {
        console.error("Пожалуйста, введите положительное число больше 0");
        return;
    }
    
    let current = n;
    const intervalId = setInterval(() => {
        console.log(current);
        current--;
        
        if (current === 0) {
            clearInterval(intervalId);
            console.log("Счет окончен!");
        }
    }, 1000);
}

// ==================== ЗАДАНИЕ 4 ====================
// 4. Написать функцию delayedSum(a, b, delayMs), которая считает сумму двух чисел 
// a + b и выводит результат через указанное количество миллисекунд delayMs.

function delayedSum(a, b, delayMs) {
    setTimeout(() => {
        const sum = a + b;
        console.log(`Сумма ${a} + ${b} = ${sum}`);
        return sum; // Возвращаем результат для возможного дальнейшего использования
    }, delayMs);
}

// ==================== ЗАДАНИЕ 5 ====================
// 5. Написать функцию repeatMessage(message, times, interval), которая выводит 
// сообщение message несколько раз (times) с паузой interval миллисекунд между выводами.

function repeatMessage(message, times, interval) {
    // Проверка на валидность входных данных
    if (times <= 0) {
        console.error("Количество повторений должно быть больше 0");
        return;
    }
    
    if (interval < 0) {
        console.error("Интервал не может быть отрицательным");
        return;
    }
    
    let count = 0;
    const intervalId = setInterval(() => {
        console.log(`[${count + 1}] ${message}`);
        count++;
        
        if (count >= times) {
            clearInterval(intervalId);
            console.log(`Сообщение "${message}" было выведено ${times} раз(а)`);
        }
    }, interval);
}

// ==================== ДЕМОНСТРАЦИЯ РАБОТЫ ФУНКЦИЙ ====================
console.log("=== ДЕМОНСТРАЦИЯ РАБОТЫ ВСЕХ ФУНКЦИЙ ===");

// 1. Демонстрация sayHello
console.log("\n1. Функция sayHello():");
console.log("Запускаем sayHello...");
sayHello();
console.log("Эта строка выведется сразу (до 'Hello') - демонстрация асинхронности");

// 2. Демонстрация sayMessage
setTimeout(() => {
    console.log("\n2. Функция sayMessage():");
    console.log("Вывод сообщения через 500мс...");
    sayMessage("Привет от sayMessage!", 500);
    console.log("Этот console.log выполнится сразу");
}, 1500);

// 3. Демонстрация countDown
setTimeout(() => {
    console.log("\n3. Функция countDown():");
    console.log("Обратный отсчет от 5:");
    countDown(5);
    console.log("Эта строка выведется сразу (до начала отсчета)");
}, 3000);

// 4. Демонстрация delayedSum
setTimeout(() => {
    console.log("\n4. Функция delayedSum():");
    console.log("Вычисление суммы с задержкой...");
    delayedSum(5, 3, 1000);
    console.log("Это сообщение появится сразу");
    delayedSum(10, 20, 1500);
}, 9000);

// 5. Демонстрация repeatMessage
setTimeout(() => {
    console.log("\n5. Функция repeatMessage():");
    console.log("Повтор сообщения 3 раза с интервалом 800мс:");
    repeatMessage("Повторяющееся сообщение", 3, 800);
    console.log("Эта строка выполнится немедленно");
}, 15000);

// ==================== ДОПОЛНИТЕЛЬНАЯ ДЕМОНСТРАЦИЯ ====================
// Демонстрация разницы синхронного и асинхронного кода
setTimeout(() => {
    console.log("\n=== ДЕМОНСТРАЦИЯ РАЗНИЦЫ СИНХРОННОГО И АСИНХРОННОГО КОДА ===");
    
    console.log("\nСИНХРОННЫЙ КОД (выполняется последовательно):");
    for (let i = 0; i < 3; i++) {
        console.log(`Синхронный вывод ${i + 1}`);
    }
    console.log("Все синхронные операции завершены");
    
    console.log("\nАСИНХРОННЫЙ КОД (выполняется с задержками):");
    console.log("Начинаем асинхронные операции...");
    
    // Асинхронные операции
    setTimeout(() => {
        console.log("Асинхронная операция 1 (через 100мс)");
    }, 100);
    
    setTimeout(() => {
        console.log("Асинхронная операция 2 (через 200мс)");
    }, 200);
    
    setTimeout(() => {
        console.log("Асинхронная операция 3 (через 300мс)");
    }, 300);
    
    console.log("Этот console.log выполнится ДО завершения асинхронных операций!");
}, 20000);

// ==================== ВАРИАНТ С ПРОМИСАМИ (опционально) ====================
// Современный подход с async/await и Promise
console.log("\n=== ВАРИАНТ С ИСПОЛЬЗОВАНИЕМ ПРОМИСОВ И ASYNC/AWAIT ===");

// Функция, возвращающая Promise
function delay(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
}

// Переписанная sayMessage с использованием Promise
function sayMessagePromise(message, delayMs) {
    return delay(delayMs).then(() => {
        console.log(message);
        return message;
    });
}

// Переписанная delayedSum с использованием async/await
async function delayedSumAsync(a, b, delayMs) {
    await delay(delayMs);
    const sum = a + b;
    console.log(`[Async] Сумма ${a} + ${b} = ${sum}`);
    return sum;
}

// Демонстрация работы с async/await
async function demonstrateAsyncFunctions() {
    console.log("\nЗапуск асинхронных функций с async/await:");
    
    try {
        console.log("1. Ждем 500мс...");
        await sayMessagePromise("Сообщение через Promise", 500);
        
        console.log("2. Вычисляем сумму с задержкой...");
        const result = await delayedSumAsync(7, 8, 700);
        console.log(`Результат суммы: ${result}`);
        
        console.log("3. Запускаем несколько асинхронных операций параллельно...");
        await Promise.all([
            sayMessagePromise("Параллельная операция 1", 300),
            sayMessagePromise("Параллельная операция 2", 400),
            sayMessagePromise("Параллельная операция 3", 500)
        ]);
        
        console.log("Все асинхронные операции завершены!");
    } catch (error) {
        console.error("Произошла ошибка:", error);
    }
}

// Запуск демонстрации async/await через некоторое время
setTimeout(() => {
    demonstrateAsyncFunctions();
}, 25000);

// ==================== ОБРАБОТКА ОШИБОК ====================
// Демонстрация функций с обработкой ошибок
setTimeout(() => {
    console.log("\n=== ПРОВЕРКА ВАЛИДАЦИИ ВХОДНЫХ ДАННЫХ ===");
    
    console.log("\nНекорректный countDown:");
    countDown(0); // Невалидный ввод
    countDown(-5); // Отрицательное число
    
    console.log("\nНекорректный repeatMessage:");
    repeatMessage("Тест", 0, 1000); // times = 0
    repeatMessage("Тест", 3, -100); // interval < 0
}, 30000);

// ==================== ИНФОРМАЦИЯ ДЛЯ ПОЛЬЗОВАТЕЛЯ ====================
console.log("\n=== ИНСТРУКЦИЯ ===");
console.log("Все функции будут выполнены последовательно с задержками.");
console.log("Обратите внимание, что сообщения 'Эта строка выведется сразу'");
console.log("появляются ДО выполнения асинхронных функций - это демонстрация");
console.log("неблокирующей природы асинхронного кода.");
console.log("\nОткройте консоль разработчика (F12) для просмотра вывода.");

// ==================== ФИНАЛЬНОЕ СООБЩЕНИЕ ====================
setTimeout(() => {
    console.log("\n=== ВЫПОЛНЕНИЕ ЗАДАНИЯ ЗАВЕРШЕНО ===");
    console.log("Все 5 функций успешно реализованы и протестированы.");
    console.log("Демонстрация разницы между синхронным и асинхронным кодом завершена.");
}, 35000);
