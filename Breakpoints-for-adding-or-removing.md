Иногда возникает потребность контролировать добавление или удаление строк, столбцов в таблице. Для этих целей предусмотрено четыре точки прерывания (колбека) с помощью которых можно вмешаться в процесс непосредственно перед началом действия.

* `_addNewRow` - метод, добавляет новую строку
* `_deleteRow` - удаляет строку
* `_addNewColumn` - сложный процесс добавления новой колонки
* `_deleteColumn` - метод для удаления столбца

Эти четыре метода имеют по два [колбека](https://github.com/AntonRzevskiy/TableEdit/wiki/Core-ES5#doaction) для каждого, но самым значимым для них является `...Before`. Выполнение каждого из четырех методов можно отменить изменив свойство `.condition`, назначив ему значение `false`. Например, следующий код прерывает добавление столбца если их суммарное количество в таблице превышает 5.

```javascript
$.TableEdid.callbacks.addNewColumnBefore = function( obj ) {
    if( this._numberOfColumns > 5 ) obj.condition = false;
    return true;
};
```

## Via aJax

Главным преимуществом прерывания является возможность асинхронно обработать действие на сервере и в зависимости от ответа продолжить или отменить его. Например, следующий код получает новую строку с сервера.

```javascript
$.TableEdid.callbacks.addNewRowBefore = function( obj ) {
    obj.condition = false;
    $.ajax({
        "url": "myurl.php",
        "context": this,
        "data": obj,
        "dataType": "json",
        "success": function( data ){
            obj.condition = true;
            obj.newRow = data;
            this._addNewRow( obj );
        }
    });
    return true;
};
```