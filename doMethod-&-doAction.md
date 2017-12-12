Эта статья посвящена детальному описанию двух методов из объекта `jQuery.TableEdid.plugin` - **doMethod** и **doAction**. Что бы легче разобраться о чем пойдет речь, предлагаю проанализировать ход моих мыслей и взглянуть на [pattern.js](https://github.com/AntonRzevskiy/TableEdit/blob/master/docs/pattern.js).

Самый актуальный функциональный каркас под номером 3, выглядит ужасающе:
```javascript
// functional framework 3
_method: function() {
    var name = 'method';
    this.doAction( name + 'Before', arguments, context );
    if (
        this.hasOwnProperty(name + 'Before') 
        && typeof this[name + 'Before'] == 'function' 
        && this[name + 'Before']() == true
        ||
        ! this.hasOwnProperty(name + 'Before')
    ) {

        // logic here

    } 
    if (this.hasOwnProperty(name + 'After') && typeof this[name + 'After'] == 'function')
        this[name + 'After']();
    this.doAction( name + 'After', arguments, context );
},
```
Мало того, что каждый метод получает около 500 лишних символов кода (представьте в масштабе 20 или 30 методов), риск возникновения ошибок при написании новых методов использующих такой паттерн, очень высок. Последним камнем преткновения в использовании может стать невозможность прямого возврата значения из тела функции. Например:
```javascript
_method: function() {
    var name = 'method';
    this.doAction( name + 'Before' );
    if (/* so long condition */) {

        // logic here
        return true;

    } 
    if (/* one more condition */)
        this[name + 'After']();
    this.doAction( name + 'After'); // never be called!!!
},
```
При естественном ходе событий, выход из метода будет осуществлен из участка отвечающего за логику метода. Это означает, что до колбеков срабатывающих после основной логики функция никогда не доберется. Так же никогда не будет возможна оптимизация хвостовых вызовов.

Первым и самым простым, а значит, как казалось бы самым правильным решением этого затруднения мог бы послужить отказ от использования колбеков "после" основной логики метода. Но здесь возникает одно но. Нет никакой уверенности что, не потребуется "доопределить" основную логику метода.

# doMethod

Вызов метода из объекта `jQuery.TableEdid.plugin` теперь возможен через `doMethod("_methodName", params)`. Метод _doMethod_ берет на себя трудности, которые возникали при написании кода обычным путем. Такой вызов не требует помещения инструкций для вызова колбеков непосредственно во внутрь метода. Для наглядности рассмотрим два примера кода, первый вызов расширяемого метода обычным путем, второй через doMethod.
```javascript
$.TableEdid.plugin = {

    _extensible: function( value ) {
        var name = 'extensible',
            params = {value: value}; // convert args to an object
        this.doAction( name + 'Before', params );
        if(this[name + 'Before'] && typeof this[name + 'Before'] == 'function' && this[name + 'Before'](params) == true || !this[name + 'Before']) {
            params.value += 5;
        }
        if(this[name + 'After'] && typeof this[name + 'After'] == 'function')
            this[name + 'After'](params);
        this.doAction( name + 'After', params );
        return params.value;
    },

};

$.TableEdid.callbacks.refresh();

$.TableEdid.callbacks.extensibleAfter = function( params ) {
    if( params.value > 6 ) params.value = 1;
    return true;
};

console.log( $.TableEdid.plugin._extensible( 1 ) ); // 6
console.log( $.TableEdid.plugin._extensible( 5 ) ); // 1
```
Согласитесь, для метода выполняющего такие простые действия слишком громоздкий код в котором легко запутаться и ошибиться. Теперь перепишем этот код используя doMethod:
```javascript
$.TableEdid.plugin = {

    _extensible: function( params ) {
        return params.value += 5;
    },

};

$.TableEdid.callbacks.refresh();

$.TableEdid.callbacks.extensibleAfter = function( params ) {
    if( params.value > 6 ) params.value = 1;
    return true;
};

console.log( $.TableEdid.plugin.doMethod("_extensible", {value: 1}); // 6
console.log( $.TableEdid.plugin.doMethod("_extensible", {value: 5}); // 1
```
Этот пример демонстрирует лаконичный подход к написанию расширяемых методов. doMethod принимает два аргумента, первый - название метода, второй - аргументы (обязательно ссылочный тип).