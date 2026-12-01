# Інженерія програмного забезпечення: лабораторні роботи 1–21

Головний репозиторій: список усіх лабораторних робіт з C#, Unity та шаблонів проєктування. Кожна робота лежить у власному репозиторії; теки `ipz-lab1` … `ipz-lab21` у цьому репозиторії ведуть на них.

## Середовище
- Unity **6.3 LTS (6000.3.29f1)**, Unity Hub 4.0
- JetBrains Rider 2026.2
- .NET SDK 10 (для консольних робіт)

## Список робіт

| № | Тема | Репозиторій | Формат |
|---|---|---|---|
| 1 | Встановлення Unity, C#, IDE; перший проєкт | [ipz-lab1](https://github.com/MrWokz/ipz-lab1) | Unity-проєкт |
| 2 | Типи даних, змінні, оператори | [ipz-lab2](https://github.com/MrWokz/ipz-lab2) | консоль .NET |
| 3 | Умовні оператори та цикли | [ipz-lab3](https://github.com/MrWokz/ipz-lab3) | консоль .NET |
| 4 | Масиви та колекції | [ipz-lab4](https://github.com/MrWokz/ipz-lab4) | консоль .NET |
| 5 | Методи та параметри | [ipz-lab5](https://github.com/MrWokz/ipz-lab5) | консоль .NET |
| 6 | Класи та об'єкти | [ipz-lab6](https://github.com/MrWokz/ipz-lab6) | консоль .NET |
| 7 | Наслідування та поліморфізм | [ipz-lab7](https://github.com/MrWokz/ipz-lab7) | консоль .NET |
| 8 | Інтерфейси та абстрактні класи | [ipz-lab8](https://github.com/MrWokz/ipz-lab8) | консоль .NET |
| 9 | Шаблони проєктування: вступ | [ipz-lab9](https://github.com/MrWokz/ipz-lab9) | Unity-проєкт |
| 10 | Singleton | [ipz-lab10](https://github.com/MrWokz/ipz-lab10) | Unity-проєкт |
| 11 | Factory Method | [ipz-lab11](https://github.com/MrWokz/ipz-lab11) | Unity-проєкт |
| 12 | Observer | [ipz-lab12](https://github.com/MrWokz/ipz-lab12) | Unity-проєкт |
| 13 | Strategy | [ipz-lab13](https://github.com/MrWokz/ipz-lab13) | Unity-проєкт |
| 14 | State | [ipz-lab14](https://github.com/MrWokz/ipz-lab14) | Unity-проєкт |
| 15 | Command | [ipz-lab15](https://github.com/MrWokz/ipz-lab15) | Unity-проєкт |
| 16 | Decorator | [ipz-lab16](https://github.com/MrWokz/ipz-lab16) | Unity-проєкт |
| 17 | Adapter | [ipz-lab17](https://github.com/MrWokz/ipz-lab17) | Unity-проєкт |
| 18 | Composite | [ipz-lab18](https://github.com/MrWokz/ipz-lab18) | Unity-проєкт |
| 19 | Facade | [ipz-lab19](https://github.com/MrWokz/ipz-lab19) | Unity-проєкт |
| 20 | Prototype | [ipz-lab20](https://github.com/MrWokz/ipz-lab20) | Unity-проєкт |
| 21 | Комбінація патернів: архітектура ігрової системи | [ipz-lab21](https://github.com/MrWokz/ipz-lab21) | Unity-проєкт |

У кожному репозиторії є `README.md` з описом реалізації, інструкцією запуску та тим, що спостерігати.

## Як запустити
- **Консольні роботи (2–8):**
  ```powershell
  dotnet run
  ```
  Команду виконати в корені відповідного репозиторію (наприклад, `ipz-lab2`).
- **Unity-проєкти (1, 9–21):** відкрити теку репозиторію в Unity Hub (Unity 6.3 LTS), відкрити сцену з `Assets/<назва роботи>/Scenes` і натиснути **Play**. Результат дивитися у вікні Console та в Game view (кнопки намальовано через `OnGUI`).

## Клонування з усіма роботами
```powershell
git clone --recurse-submodules https://github.com/MrWokz/ipz-labs.git
```
