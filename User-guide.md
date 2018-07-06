Разделы руководства пользователя:
1. [Введение](#%D0%92%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5).
2. [Использование](#%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5).
3. [Настройки](#%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8).
4. API Функции.
5. Колбеки.
6. События.

## Введение
JavaScript плагин TableEdit предназначен для построения редактируемых HTML таблиц. Поддерживает добавление, удаление строк и столбцов. Работает с растянутыми ячейками таблицы (атрибуты "_rowspan_" и "_colspan_"). Есть возможность изменять содержимое каждой ячейки. Поведение плагина может быть легко адаптированно под любую задачу связанную с отправкой или получением данных с сервера.

## Использование

#### Вызов для jQuery объектов
Вызов функции для объектов jQuery возможен как по цепочке:
```
jQuery('#Selector').TableEdit();
```
Так и для кэшированных переменных (коллекций) jQuery:
```
var tables = jQuery('table'); // находим все таблицы на странице
tables.TableEdit();
```

#### Вызов для массивов или json data
Исходные данные для таблицы могут быть в виде массива, который должен быть составлен по определенным правилам.
* Строки это - индексированные массивы типа _Array_.
* Ячейки это - объекты с набором свойств.

Простой пример массива:
```
var table = [ // Массив таблицы
    [ // Строка
        {"value":"head 1"}, {"value":"head 2"}, {"value":"head 3","settings":{"class":"danger"}} // Ячейки
    ],
    [ {"value":"value"}, {"value":"value"}, {"value":"value","settings":{"class":"warning"}} ],
    [ {"value":"value"}, {"value":"value"}, {"value":"value","settings":{"class":"warning"}} ],
    [ {"value":"value"}, {"value":"value"}, {"value":"value","settings":{"class":"warning"}} ]
];
```
Для такой таблицы можно также использовать вызов по цепочке:
```
table.TableEdit();
```

## Настройки
Настройки таблицы могут быть двух типов. Первый глобальный (будут применены ко всем таблицам). Второй тип локальный (применимы к конкретной таблице). Оба вида настроек должны быть упакованы в объект.
#### Применение глобальных настроек
```
jQuery.TableEdit.plugin = {
    controlOrientation: 'right',
    stubElements: ''
};
```
Теперь все новые вызовы функции `TableEdit()` подхватят новые настройки. Фактически такой способ переопределяет свойства находящиеся в плагине. Будьте внимательны с переопределением свойств, есть риск вызвать ошибку в работе плагина.

#### Применение локальных настроек
```
jQuery('#table').TableEdit({
    controlOrientation: 'left',
    stubElements: '<div class="stub"></div>'
});
```
Передав объект с настройками в вызов функции, они будут использованы единожды, не переопределяя глобальные.

#### Перечень настроек (свойств) плагина

<details>
    <summary>topControlsElements - string</summary>
    элементы управления колонками таблицы расположенные в шапке таблицы
<hr></details>
<details>
    <summary>bottomControlsElements - string</summary>
    элементы управления колонками таблицы расположенные внизу таблицы
<hr></details>
<details>
    <summary>rowControlsElements - string</summary>
    элементы управления строками таблицы расположенные в каждой строке
<hr></details>
<details>
    <summary>stubElements - string</summary>
    элементы находящиеся в thead и tfoot таблицы над и под элементами управления строками
<hr></details>
<details>
    <summary>controlOrientation - string</summary>
    ориентация таблицы определяет с какой стороны будут находится элементы управления. <strong>right</strong> - справа (по умолчанию). <strong>left</strong> - слева.
<hr></details>

Свойства, названия которых заканчиваются на ..._Elements_ будут использованы функцией [jQuery.html()](http://api.jquery.com/html/) при построении таблицы, следует учитывать это.

## API Функции

Каждый вызов `$.fn.TableEdit()` возвращает:
* для jQuery объектов - контекст для возможности продления цепочки.
* для массивов - доработанный массив функцией (аналог свойства `$.TableEdit.localPlugin.dataTableArray`)

Метод `$.TableEdit.callbacks.refresh()` возвращает объект:
* _recent_ - свойство содержит массив имен, только что добавленных колбеков.
* _eachCallback_ - метод, принимает функцию для перебора массива _recent_.

## Колбеки

Колбеки являются основным средством для надстройки плагина jQuery.TableEdit. Они делятся на две логических группы:
1. Закрепленные - колбеки добавленные в объект `$.TableEdit.callbacks`, применимы для всех таблиц.
2. Временные - колбеки переданные в вызов функции `$.fn.TableEdit()`.

#### Примечание:
**Закрепленных колбеков** может быть неограниченное количество с одинаковым именем, так как, они хранятся в массиве и вызываются поочередно. **Временный колбек** может быть только один.

#### Список колбеков

| имя | параметры* |
|---|---|
| createTableManagerBefore | selector |
| createTableManagerAfter | selector |
| defineTypeBefore | selector |
| defineTypeAfter | selector |
| compileTableBefore | undefined |
| compileTableAfter | undefined |
| createHeaderBefore | $tr, tableHead |
| createHeaderAfter | $tr, tableHead |
| setMatrixBefore | $td, col, colIndex, row, rowIndex |
| setMatrixAfter | $td, col, colIndex, row, rowIndex |
| createRowControlsBefore | $tr, tableHead |
| createRowControlsAfter | $tr, tableHead |
| createTopControlsBefore | $tr |
| createTopControlsAfter | $tr |
| addStubBefore | $tr |
| addStubAfter | $tr |
| createBottomControlsBefore | $tr |
| createBottomControlsAfter | $tr |
| addTableBefore | selector |
| addTableAfter | selector |
| defineOutputConteinerBefore | selector |
| defineOutputConteinerAfter | selector |
| defineOutputMethodBefore | method |
| defineOutputMethodAfter | method |
| eventsBindBefore | undefined |
| eventsBindAfter | undefined |
| cellConfigurationBefore | $td, settings |
| cellConfigurationAfter | $td, settings |
| createRowBefore | $tr, index, row |
| createRowAfter | $tr, index, row |
| createCellBefore | $tr, $td, row, rowIndex, col, colIndex |
| createCellAfter | $tr, $td, row, rowIndex, col, colIndex |
| convertTableToArrayBefore | cell, row, rows, search, selector |
| convertTableToArrayAfter | cell, row, rows, search, selector |
| getSettingsFromCellBefore | $element, settings |
| getSettingsFromCellAfter | $element, settings |
| cellEditingStartBefore | $menuContainer, $menuContent, $menuCss, $target, $targetContent, $targetCss, event, targetOffset |
| cellEditingStartAfter | $menuContainer, $menuContent, $menuCss, $target, $targetContent, $targetCss, event, targetOffset |
| cellEditingStopBefore | $target, event, formElement, newValue |
| cellEditingStopAfter | $target, event, formElement, newValue |
| saveBackCellBefore | rowIndex, colIndex, saving, newValue |
| saveBackCellAfter | rowIndex, colIndex, saving, newValue |
| changeBefore | rowIndex, colIndex, cell, newData, getTune, isStretched, adding, remove, stretchError |
| changeAfter | rowIndex, colIndex, cell, newData, getTune, isStretched, adding, remove, stretchError |
| handleContractionBefore | rowIndex, colIndex, cell, newData, getTune, isStretched, adding, remove, stretchError |
| handleContractionAfter | rowIndex, colIndex, cell, newData, getTune, isStretched, adding, remove, stretchError |
| defaultValueNewCellBefore | {} |
| defaultValueNewCellAfter | {} |
| getFrontRowBefore | rowIndex, $tr |
| getFrontRowAfter | rowIndex, $tr |
| getFrontCellBefore | row, $td, col |
| getFrontCellAfter | row, $td, col |
| handleStretchingBefore | rowIndex, colIndex, cell, newData, getTune, isStretched, adding, remove, stretchError |
| handleStretchingAfter | rowIndex, colIndex, cell, newData, getTune, isStretched, adding, remove, stretchError |
| emptyCellBefore | {} |
| emptyCellAfter | {} |
| handleValueChangingBefore | rowIndex, colIndex, cell, newData, getTune, isStretched, adding, remove, stretchError |
| handleValueChangingAfter | rowIndex, colIndex, cell, newData, getTune, isStretched, adding, remove, stretchError |
| addNewRowBefore | count, scene, direction, checkedRow, newRow, shiftIndex |
| addNewRowAfter | count, scene, direction, checkedRow, newRow, shiftIndex |
| correctCellBefore | rowIndex, colIndex, correct, property |
| correctCellAfter | rowIndex, colIndex, correct, property |
| addNewColBefore | count, scene, part, rowIndex, checkedCell, newCol |
| addNewColAfter | count, scene, part, rowIndex, checkedCell, newCol |
| deleteColBefore | $tr, checkedCell, count, part, pullOutIndex, rowIndex, scene |
| deleteColAfter | $tr, checkedCell, count, part, pullOutIndex, rowIndex, scene |
| deleteRowBefore | count, direction, nextRow, pullOutIndex, pullOutRow, scene |
| deleteRowAfter | count, direction, nextRow, pullOutIndex, pullOutRow, scene |
