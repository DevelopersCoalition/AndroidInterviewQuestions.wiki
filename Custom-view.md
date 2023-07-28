# Гайдлайны `custom view`

## Когда может понадобиться
* Специфичный дизайн или анимация
* Специфичная обработка жестов
* Улучшение производительности

## Способы создания
* Расширение функциональности стандартного `View` или `ViewGroup`
> Допустим, что нам не хватает стандартных возможностей `Button`. Мы создаём свой класс и наследуемся от класса `android.widget.Button`. Затем переопределяем методы для отображения и обработки событий. Этот подход используется для дополнения функциональности существующих элементов `View` или изменения их внешнего вида.
* Создание класса `View` с нуля
> Создаем класс, который наследуется от класса `View`, а затем переопределяем методы для отображения и обработки событий. Этот метод пригодится для создания сложных и уникальных пользовательских интерфейсов (progressbar, графики или диаграммы).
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
* **Конструктор с двумя параметрами** `constructor(context: Context?, attrs: AttributeSet?)`. Используется для создания `View` с использованием XML-макета. В этом конструкторе можно получить значения атрибутов `View`, указанных в XML-разметке, и использовать их для настройки свойств `custom view`.
* **Конструктор с тремя параметрами** `constructor(context: Context?, attrs: AttributeSet?, defStyleAttr: Int)`. Вызывается при создании `View` с помощью XML-разметки и задании значения стиля `defStyleAttr` (атрибуты по умолчанию) из темы.
* **Конструктор с четырьмя параметрами** `constructor(context: Context?, attrs: AttributeSet?, defStyleAttr: Int, defStyleRes: Int)`. Используется для создания `View` с использованием XML-макета, со стилем из темы и/или с ресурсом стиля.

# Методы жизненного цикла

* `onAttachToWindow`

> После вызова данного метода, наша View прикрепляется к нашему Activity.

* `onMeasure`

> Конечная цель метода `onMeasure` - определить размер и расположение `View` на экране. В качестве параметров он принимает две переменные `widthMeasureSpec` и `heightMeasureSpec`, которые в свою очередь представляют собой требования измерения ширины и высоты `View`. При переопределении данного метода, необходимо указать ширину и высоту `View` самостоятельно, используя метод `setMeasuredDimension`.
`MeasureSpec` - это класс, используемый для определения размеров `View` в Android. Когда `View` помещается на экран, ей нужно знать, какое место ей предоставлено, чтобы правильно расположиться и отобразиться. MeasureSpec состоит из двух основных компонентов: размера и режима измерения.
Режим измерения может быть одним из трех типов:
> * `EXACTLY` - размер View должен быть задан точно (например, в `dp` или `px`). Это может быть указано в макете `View` с атрибутом `android:layout_width` или `android:layout_height` со значением фиксированной ширины или высоты.
> * `AT_MOST` - `View` может быть любого размера, который не превышает указанный максимальный размер, например, `layout_width="wrap_content"`. Это означает, что `View` может иметь любой размер, пока он не превышает размер родительского контейнера.
> * `UNSPECIFIED` - размер `View` может быть любым, не ограниченным размером родителя. Скорее всего `View` находится в скролящемся контейнере или где-то был вызван meausure для собственных измерений. В таком случае в `size` всегда 0.

> Для того, чтобы получить размеры `View` на основе `MeasureSpec`, можно использовать методы `MeasureSpec.getSize()` и `MeasureSpec.getMode()`:
> * `getSize(measureSpec: Int)` - извлекает размер из заданного объекта `MeasureSpec`.
> * `getMode(measureSpec: Int)` - извлекает режим из заданного объекта `MeasureSpec`.

```kotlin
override fun onMeasure(widthMeasureSpec: Int, heightMeasureSpec: Int) {
    val desiredWidth = 100 // Предполагаемая ширина View
    val desiredHeight = 100 // Предполагаемая высота View

    val widthMode = MeasureSpec.getMode(widthMeasureSpec)
    val widthSize = MeasureSpec.getSize(widthMeasureSpec)
    val heightMode = MeasureSpec.getMode(heightMeasureSpec)
    val heightSize = MeasureSpec.getSize(heightMeasureSpec)

    val width = when (widthMode) {
        MeasureSpec.EXACTLY -> widthSize // Задан конкретный размер для ширины
        MeasureSpec.AT_MOST -> min(desiredWidth, widthSize) // Размер не должен превышать заданный размер
        else -> desiredWidth // Задать предпочтительный размер, если точного или максимального размера не задано
    }

    val height = when (heightMode) {
        MeasureSpec.EXACTLY -> heightSize // Задан конкретный размер для высоты
        MeasureSpec.AT_MOST -> min(desiredHeight, heightSize) // Размер не должен превышать заданный размер
        else -> desiredHeight // Задать предпочтительный размер, если точного или максимального размера не задано
    }

    setMeasuredDimension(width, height) // Устанавливаем фактический размер View
}
```

> Когда `View` назначается размер, менеджер компоновки предполагает, что размер включает все отступы `View`.

```kotlin
override fun onMeasure(widthMeasureSpec: Int, heightMeasureSpec: Int) {
    // Try for a width based on our minimum
    val minw: Int = paddingLeft + paddingRight + suggestedMinimumWidth
    val w: Int = View.resolveSizeAndState(minw, widthMeasureSpec, 1)

    // Whatever the width ends up being, ask for a height that would let the pie
    // get as big as it can
    val minh: Int = View.MeasureSpec.getSize(w) - textWidth.toInt() + paddingBottom + paddingTop
    val h: Int = View.resolveSizeAndState(minh, heightMeasureSpec, 0)

    setMeasuredDimension(w, h)
}
```

> Вспомогательный метод `resolveSizeAndState()` используется для создания окончательных значений ширины и высоты. Этот помощник возвращает соответствующее значение `View.MeasureSpec`, сравнивая желаемый размер представления со спецификацией, переданной в `onMeasure()`.

> `onMeasure()` не имеет возвращаемого значения. Вместо этого метод сообщает о своих результатах, вызывая `setMeasuredDimension()`. Вызов этого метода обязателен. Если пропустить этот вызов, класс `View` выдаст исключение во время выполнения.

* `onLayout`

> Метод `onLayout()` вызывается при каждом изменении размера и позиции `View`, в том числе при его создании и перерисовке. Обычно этот метод переопределяется в `custom view` только в том случае, когда в нем есть дочерние `View`, которые нужно разместить в определенном порядке. При работе с обычными `View` вряд ли пригодится переопределять этот метод.

* `onDraw`

> Основной метод при разработке собственной `View`. При переопределении метода `onDraw()` используется объект `Canvas`, на котором можно рисовать графические элементы. Также в этом методе можно использовать объекты `Paint` и `Path`, которые определяют стиль и форму рисуемых элементов.

> Создание объектов в `onDraw()` может привести к лишним затратам памяти и ухудшению производительности приложения. Метод `onDraw()` вызывается при каждой перерисовке `View`, поэтому слишком частое создание новых объектов `Paint` может вызвать нагрузку на сборщик мусора. Вместо этого рекомендуется создать объект `Paint` в конструкторе класса или в другом подходящем методе и переиспользовать его в методе `onDraw()`.

* `onSizeChanged`

> Метод `onSizeChanged()` вызывается, когда `View` впервые назначается размер и при изменении размеров `View` (смена ориентация устройства, изменение размера родительского контейнера) и может быть переопределен в `custom view` для реакции на эти изменения. В `onSizeChanged()` мы как раз выполняем нужные расчеты, подготавливаем данные для дальнейшей отрисовки в методе `onDraw()`. В идеале, мы не ведем никакие расчеты в `onDraw()`, а берем конкретные подготовленные значения и просто рисуем.

* Управление состоянием

> Методы `onSaveInstanceState()` и `onRestoreInstanceState()` позволяют сохранять и восстанавливать состояние `Vie`w в случае, когда система уничтожает и пересоздает `View`, например, при повороте экрана или при нехватке памяти.

> Метод `onSaveInstanceState()` вызывается перед уничтожением `View`, и в нем необходимо сохранить состояние. В этом методе можно поместить все нужные нам данные в `Bundle`.

> Метод `onRestoreInstanceState()` вызывается после того, как `View` была пересоздана, чтобы восстановить ее состояние из `Bundle`. Метод `onRestoreInstanceState()` может вызываться после метода `onFinishInflate()`, поэтому необходимо учитывать это при восстановлении состояния `View`. Эти методы могут работать только с `Serializable` или `Parcelable`.

![image](https://github.com/DevelopersCoalition/AndroidInterviewQuestions/assets/90860710/a49960a7-1f07-46d6-b598-0677fb65e783)

![image](https://github.com/DevelopersCoalition/AndroidInterviewQuestions/assets/90860710/d1e82503-bf3c-41ca-88ce-cf25833a7268)

Среди преимуществ использования BaseSavedState - автоматическая обработка superState и более интеллектуальное управление памятью. При повороте экрана с помощью BaseSavedState состояние дочерних элементов не сохраняется в разреженный массив, а сохраняется в памяти: при повороте экрана системе действительно не нужно освобождать всю память, что не вызывает ненужных накладных расходов.

### Иерархия состояний:

* Save state

> saveHierarchyState(SparseArray<Parcelable> container)

> dispatchSaveInstanceState(SparseArray<Parcelable> container)

> onSaveInstanceState()

* Restore state

> restoreHierarchyState(SparseArray<Parcelable> container)

> dispatchRestoreInstanceState(SparseArray<Parcelable> container)

> onRestoreInstanceState(Parcelable state)

```java
public void saveHierarchyState(SparseArray container) {
    dispatchSaveInstanceState(container);
}
```

```java
@Override
protected void dispatchSaveInstanceState(SparseArray<Parcelable> container) {
    super.dispatchSaveInstanceState(container);
    final int count = mChildrenCount;
    final View[] children = mChildren;
    for (int i = 0; i < count; i++) {
        View c = children[i];
        if ((c.mViewFlags & PARENT_SAVE_DISABLED_MASK) != PARENT_SAVE_DISABLED) {
            c.dispatchSaveInstanceState(container);
        }
    }
}
```

```java
protected void dispatchSaveInstanceState(SparseArray<Parcelable> container) {
    if (mID != NO_ID && (mViewFlags & SAVE_DISABLED_MASK) == 0) {
        mPrivateFlags &= ~PFLAG_SAVE_STATE_CALLED;
        Parcelable state = onSaveInstanceState();
        if ((mPrivateFlags & PFLAG_SAVE_STATE_CALLED) == 0) {
            throw new IllegalStateException(
                    "Derived class did not call super.onSaveInstanceState()");
        }
        if (state != null) {
            // Log.i("View", "Freezing #" + Integer.toHexString(mID)
            // + ": " + state);
            container.put(mID, state);
        }
    }
}
```

Каждое состояние хранится в одном контейнере и является общим для всей иерархии представлений.

![image](https://github.com/DevelopersCoalition/AndroidInterviewQuestions/assets/90860710/1f75a503-8b6b-4481-b3af-89939102021d)

Теги `@+id/customViewSwitch` и `@+id/customViewEditText` повторяются, поэтому сгенерированный разреженный массив сохраняет дочерние элементы `@+id/switch1`, затем `@+id/switch2` и, наконец, `@+id/switch3`.

При использовании одинаковых id у дочерних View сохранится и восстановится состояние только последней View с соответствующим id, так как состояние маппится в контейнере по id. 

![image](https://github.com/DevelopersCoalition/AndroidInterviewQuestions/assets/90860710/c1a3dba4-c0db-43af-bdd5-cd030459bfa3)

Способы решения проблемы в статье:
https://www.netguru.com/blog/how-to-correctly-save-the-state-of-a-custom-view-in-android

![image](https://github.com/DevelopersCoalition/AndroidInterviewQuestions/assets/90860710/d480dfbb-6fc9-4450-b8d1-8a8735ec340f)

https://github.com/stramek/CustomViewStatePlayground

* `onTouchEvent`

> Это один из методов обработки событий пользовательского ввода в `View`. Вызывается при каждом событии касания на `View`, например при нажатии, перемещении или отпускании пальца. 

> `MotionEvent.ACTION_CANCEL` - когда обработку touch перехватил другой элемент, например, при скролле; следует рассматривать как завершение взаимодействия пользователя с `View`. `MotionEvent.ACTION_POINTER_DOWN` или `MotionEvent.ACTION_POINTER_UP` - для multitouch.

## Touches

* `dispatchTouchEvent` - `true`, если нужно получать дальше events при текущем взаимодействии
* `onInterceptTouchEvent` - `true`, если нужно остановить распространение event дочерним элементам, только для `ViewGroup`
* `onTouchEvent` - `true`, если удалось обработать событие. Если `false`, то обработка touches пойдет вверх по иерархии к родителю.

![image](https://github.com/DevelopersCoalition/AndroidInterviewQuestions/assets/90860710/533b8efb-93ca-4e77-a97e-65399809abf2)

`OnTouchListener` приоритетнее чем `OnTouchEvent`.

## Обновление `View`

Существуют два метода, которые заставляют `View` перерисовываться:
* `invalidate()` - используется, когда нужно только перерисовать элемент.
* `requestLayout()` - используется, когда нужно изменить размеры `View`. Если у `View` были изменены размеры и/или позиция, необходимо вызвать метод `requestLayout()`, после которого последует вызов методов согласно жизненному циклу `View`, т.е. `onMeasure()` → `onLayout()` → `onDraw()`.

> `invalidate()` и `requestLayout()` - эти вызовы имеют решающее значение для обеспечения надежного поведения `View`. Необходимо вызвать `invalidate` у `View` после любого изменения его свойств, которое может изменить его внешний вид, чтобы система знала, что его необходимо перерисовать. Необходимо вызвать `requestLayout()`, если свойство изменяется таким образом, что это может повлиять на размер или форму `View`. Если забыть о вызовах этих методов, это может привести к трудно обнаруживаемым ошибкам. Следует учесть, что `requestlayout` не гарантирует вызов `invalidate`, поэтому с `requestlayout` следует вызвать `invalidate`.

> `invalidate()` и `requestLayout()` не выполняют действие незамедлительно, они лишь изменяют флаг, что нужно произвести действия при следующем проходе `Looper`. Если, например, вызвать N раз любой из этих методов, он вызовется только 1 раз.

> Когда `View` вызывает `requestLayout()`, система пользовательского интерфейса Android просматривает всю иерархию `View`, чтобы определить, насколько большим должно быть каждое представление. Если он обнаружит конфликтующие измерения, он может пройти иерархию несколько раз.

```kotlin
fun isShowText(): Boolean {
    return mShowText
}

fun setShowText(showText: Boolean) {
    mShowText = showText
    invalidate()
    requestLayout()
}
```

## Этап измерения и компоновки

![image](https://github.com/DevelopersCoalition/AndroidInterviewQuestions/assets/90860710/bc939812-dc14-4037-9fb3-ebebba255ea9)

1. Дочернее `View` определяет `LayoutParams` программно или в XML, а родитель извлекает эти значения с помощью `getLayoutParams()`.
2. Родитель вычисляет `MeasureSpecs` и передает их вниз с помощью `child.measure()`.
3. Метод `onMeasure()` вызывается с параметрами `MeasureSpecs`. В этом методе `View` вычисляет желаемую ширину/высоту и устанавливает ее с помощью `setMeasuredDimension`.
4. Следующий и заключительный этап - этап компоновки. На этом этапе родитель вызывает `child.layout()` и устанавливает окончательный размер и положение дочернего элемента. При реализации собственного представления следует переопределять метод `onLayout()` только в том случае, если у представления есть другие подпредставления.

## Атрибуты

### Определение атрибутов

Для этого нужно создать XML-файл в папке `res/values` с расширением `attrs.xml` и описать там нужные атрибуты.
```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
   <declare-styleable name="PieChart">
       <attr name="showText" format="boolean" />
       <attr name="labelPosition" format="enum">
           <enum name="left" value="0"/>
           <enum name="right" value="1"/>
       </attr>
   </declare-styleable>
</resources>
```

### Использование атрибутов

```kotlin
class CustomView @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : View(context, attrs, defStyleAttr) {

    private var customText: String? = null
    private var customTextColor: Int = Color.BLACK

    init {
        val typedArray = context.obtainStyledAttributes(attrs, R.styleable.CustomView, defStyleAttr, 0)
        customText = typedArray.getString(R.styleable.CustomView_customText)
        customTextColor = typedArray.getColor(R.styleable.CustomView_customTextColor, Color.BLACK)
        typedArray.recycle()
    }

    // остальной код
}
```

Когда представление создается из макета XML, все атрибуты в теге XML считываются из пакета ресурсов и передаются в конструктор представления как `AttributeSet`. Хотя можно напрямую считывать значения из AttributeSet, это имеет некоторые недостатки:
* Ссылки на ресурсы в значениях атрибутов не разрешаются.
* Стили не применяются.
Вместо этого передайте `AttributeSet` в методе `getStyledAttributes()`. Этот метод возвращает массив значений `TypedArray`, которые уже разыменованы и стилизованы.
Компилятор ресурсов Android делает много работы, чтобы упростить вызов getStyledAttributes(). Для каждого ресурса `<declare-styleable>` в каталоге `res/` сгенерированная `R.java` определяет как массив идентификаторов атрибутов, так и набор констант, определяющих индекс для каждого атрибута в массиве.
После извлечения значения мы обязательно вызываем метод `typedArray.recycle()`, чтобы освободить ресурсы.

## Accessibility

`View` должно поддерживать различные размеры экрана, плотность экрана и различные соотношения сторон как в портретном, так и в ландшафтном режиме.

## RenderEffect

В **Android 12** (уровень **API 31**) добавлен класс `RenderEffect`, который применяет общие графические эффекты, такие как размытие, цветовые фильтры, эффекты шейдера Android и другие, к объектам `View` и иерархиям рендеринга. Эффекты можно комбинировать либо как цепочку эффектов (состоящую из внутреннего и внешнего эффекта), либо как смешанные эффекты. Различные устройства Android могут поддерживать или не поддерживать эту функцию из-за ограниченной вычислительной мощности.

## Жесты

`Touch events` сами по себе не особенно полезны. Современные пользовательские интерфейсы определяют взаимодействие с помощью жестов, таких как _tapping_, _pulling_, _pushing_, _flinging_ и _zooming_. Для преобразования сырых `Touch events` в жесты Android предоставляет `GestureDetector`.

```kotlin
private val myListener =  object : GestureDetector.SimpleOnGestureListener() {
    override fun onDown(e: MotionEvent): Boolean {
        return true
    }
}

private val detector: GestureDetector = GestureDetector(context, myListener)
```

Независимо от того, используется ли `GestureDetector.SimpleOnGestureListener`, всегда нужно реализовывать метод `onDown()`, который возвращает значение `true`. Этот шаг необходим, поскольку все жесты начинаются с сообщения `onDown()`. Если вернуть `false` из `onDown()`, как это делает `GestureDetector.SimpleOnGestureListener`, система предполагает, что следует игнорировать остальную часть жеста, а другие методы `GestureDetector.OnGestureListener` никогда не вызываются.
Единственный раз, когда нужно вернуть `false` из `onDown()`, это если нужно игнорировать весь жест.

```kotlin
override fun onTouchEvent(event: MotionEvent): Boolean {
    return detector.onTouchEvent(event).let { result ->
        if (!result) {
            if (event.action == MotionEvent.ACTION_UP) {
                stopScrolling()
                true
            } else false
        } else true
    }
}
```

## `ViewGroup`

Мы можем рисовать только поверх `ViewGroup`. Для рисование используется не `onDraw` (хотя можно использовать и его, произведя кое-какие настройки), а `dispatchDraw`.

## Рисование текста

![image](https://github.com/DevelopersCoalition/AndroidInterviewQuestions/assets/90860710/4c2a7ec2-c21d-4860-a060-a6b72c941ca1)

По вертикали рисование текста идет относительно `baseline`, с которой ассоциируется координата `y = 0`.
Layouts для отрисовки текста:
* `BoringLayout` - простой однострочный текст
* `StaticLayout` - многострочный неизменяемый текст, с помощью него можно вычислять высоту текста
* `DynamicLayout` - изменяемый

`PorterDuff` - способ наложения одного изображения на другое

![image](https://github.com/DevelopersCoalition/AndroidInterviewQuestions/assets/90860710/d2d540dd-aa50-457c-8461-6ed7ca2f0942)
![image](https://github.com/DevelopersCoalition/AndroidInterviewQuestions/assets/90860710/5e629497-4173-4a89-8156-d2d4e6bd0275)

## Полезные ресурсы

https://www.youtube.com/watch?v=2fGI0TQkRY4&list=PL0SwNXKJbuNks7zOqvVTFRkM_unoIAC45
https://www.youtube.com/watch?v=FKe4vqT4zpc&list=PL0SwNXKJbuNks7zOqvVTFRkM_unoIAC45&index=2
https://dev.to/rubicon_dev/creating-custom-views-in-android-4n8b
https://habr.com/ru/articles/727744/
https://habr.com/ru/articles/730924/
https://www.netguru.com/blog/how-to-correctly-save-the-state-of-a-custom-view-in-android