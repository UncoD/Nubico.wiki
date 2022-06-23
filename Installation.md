# Установка библиотеки
Nubico можно установить с помощью [Nuget](https://www.nuget.org/packages/UncoD.Nubico)

Сначала создаём пустой проект консольного приложения .NET 6.0  
![create](./images/install/1.png)

После через nuget добавляем библиотеку
![add_package](./images/install/2.png)

На этом установка закончена!

Для проверки работоспособности в `Program.cs` можно добавить следующий код. Он просто выводит текст в окне приложения.

``` C#
using Nubico.GameBase;
using Nubico.Objects;
using SFML.Window;

public class Program
{
    // Главный класс игры
    public class MyGame : Game
    {
        public MyGame(int width, int height, string name, Styles style = Styles.Close) : base(width, height, name, style)
        {
        }
    }

    // Класс игровой сцены
    public class MyScene : GameScene
    {
        public MyScene()
        {
            var text = new TextObject("Test", 100, 100);
            AddToScene(text);
        }
    }

    public static void Main()
    {
        // Создаем игру, задаём сцену и запускаем игровой цикл
        // Размер игрового окна: 500x400px, "My game" - заголовок окна
        var game = new MyGame(500, 400, "My game");
        game.SetCurrentScene(new MyScene());
        game.Start();
    }
}
```

Запускаем и видим, что всё работает
![add_package](./images/install/3.png)