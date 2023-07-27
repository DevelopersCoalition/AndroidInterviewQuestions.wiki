# Гайдлайны custom view

## Когда может понадобиться
* Специфичный дизайн или анимация
* Специфичная обработка жестов
* Улучшение производительности

## Способы создания
* Расширение функциональности стандартного `View` или `ViewGroup`
> Допустим, что нам не хватает стандартных возможностей Button. Мы создаём свой класс и наследуемся от класса android.widget.Button. Затем переопределяем методы для отображения и обработки событий. Этот подход используется для дополнения функциональности существующих элементов View или изменения их внешнего вида.
* Создание класса View с нуля
> Создаем класс, который наследуется от класса View, а затем переопределяем методы для отображения и обработки событий. Этот метод пригодится для создания сложных и уникальных пользовательских интерфейсов (прогресс-бар, графики или диаграммы).
* Использовать существующие библиотеки
> Можно использовать существующие библиотеки, которые предоставляют набор готовых компонентов и методов для построения UI и могут быть настроены под ваш проект. Такой подход позволяет сэкономить время на разработку, но ограничивает вас возможностями библиотеки.

## Жизненный цикл
![image](https://github.com/DevelopersCoalition/AndroidInterviewQuestions/assets/90860710/fe18041b-ae4c-4e2b-9a29-f12980bed586)

Мы можем переопределить методы жизненного цикла:

![image](https://github.com/DevelopersCoalition/AndroidInterviewQuestions/assets/90860710/9b851eb9-1ac1-4c29-b7a3-f518f21d3e99)

## Конструкторы
Создание `View` начинается с конструктора с различными параметрами: `Context`, `AttributeSet`, `defStyleAttr` и `defStyleRes`. `View` имеет четыре конструктора, и нужно будет переопределить хотя бы один из них:

```kotlin
class TestView : View {
    constructor(context: Context?) : super(context)
    constructor(context: Context?, attrs: AttributeSet?) : super(context, attrs)
    constructor(context: Context?, attrs: AttributeSet?, defStyleAttr: Int) : super(
        context,
        attrs,
        defStyleAttr
    )

    constructor(
        context: Context?,
        attrs: AttributeSet?,
        defStyleAttr: Int,
        defStyleRes: Int
    ) : super(context, attrs, defStyleAttr, defStyleRes)
}
```
В Kotlin можно использовать `@JvmOverloads`. Эта аннотация генерирует все возможные комбинации параметров конструктора, которые могут быть использованы при вызове из Java.

```kotlin
class TestView @JvmOverloads constructor(
    context: Context, attrs: AttributeSet? = null, defStyleAttr: Int = 0, defStyleRes: Int = 0
) : View(context, attrs, defStyleAttr) {
    // Your code here
}
```

* **Конструктор с одним параметром** `constructor(context: Context?)`. Используется для создания `View` из кода.
* **Конструктор с двумя параметрами** `constructor(context: Context?, attrs: AttributeSet?)`. Используется для создания `View` с использованием XML-макета. В этом конструкторе можно получить значения атрибутов `View`, указанных в XML-разметке, и использовать их для настройки свойств custom view.
* **Конструктор с тремя параметрами** `constructor(context: Context?, attrs: AttributeSet?, defStyleAttr: Int)`. Вызывается при создании `View` с помощью XML-разметки и задании значения стиля `defStyleAttr` из темы.
* **Конструктор с четырьмя параметрами** `constructor(context: Context?, attrs: AttributeSet?, defStyleAttr: Int, defStyleRes: Int)`. Используется для создания `View` с использованием XML-макета, со стилем из темы и/или с ресурсом стиля.