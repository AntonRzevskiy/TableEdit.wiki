Эта статья посвящена детальному описанию возможностей ядра плагина `TableEdit` в свободной форме изложения.

# Ядро плагина.
Перед тем как использовать то, что используется я просмотрел если не все то почти все известные паттерны для создания конструктора. Поскольку плагин использует jQuery, мне не хотелось писать сложный код, который поймут только матерые программисты. С другой стороны мне хотелось оставить как можно больше простора для творчества. Так родился этот франкенштейн. Другими словами можно сказать, что ядро построено на паттерне "Паразитный Защищенный Конструктор".
## Теперь к делу

С первых строк кода:
```javascript
(function ($, window) {

    'use strict';

    if (!window.jQuery) {
        return;
    }

})(jQuery, window);
```
Становится ясно, что без jQuery плагин работать не будет. Затем в библиотеку jQuery добавляется новый объект `TableEdit` и функция `TableEdit`.

```javascript
$.TableEdit = {};

$.fn.TableEdit = function( options ) {};
```
Тут ничего интересного. Такой подход является распространенным для добавления пользовательских функций в jQuery. Единственный аргумент `options` для функции `TableEdit` не является обязательным и как во многих плагинах позволяет ввести пользовательские надстройки для плагина в момент вызова.

Интересное начинается с нераспространенного подхода к добавлению свойств в объект `TableEdit`, через `Object.defineProperties` подробнее об этом методе можно прочесть на [developer.mozilla](https://developer.mozilla.org/ru/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperties). Я лишь скажу, что на практике я такого не встречал. Но тем не менее меня это не остановило, так как благодаря `Object.defineProperties` можно создать защищенные свойства для объекта.

Защищенные свойства в объект добавляются попарно. Одно свойство для хранения, другое для добавления и получения из свойства хранилища (инкапсуляция). Наглядный пример:
```javascript
Object.defineProperties($.TableEdit, {

    _plugin: {
        value: {}
    },

    plugin: {
        get: function() {
            return this._plugin;
        },
        set: function( newSettings ) {
            if ( newSettings instanceof Object ) {
                $.extend(true, this._plugin, newSettings);
            }
        }
    },

});
```
Из кода видно, что `$.TableEdit.plugin` вернет объект `$.TableEdit._plugin` а, добавить новое свойство или метод в объект можно без особого труда:
```javascript
$.TableEdit.plugin = {
    newMethod: function() {},
    newProperty: 'some'
}
```
или:
```javascript
$.TableEdit.plugin.newMethod = function() {};
$.TableEdit.plugin.newProperty = 'some';
```
К чему я все это... Ядро плагина устроено так, что любой может дописывать что то своё без непосредственного вмешательства в исходный код ядра плагина. Так устроены все дополнительные плагины "аддоны", расширяющие функциональную часть ядра нисколько не вмешиваясь в его устройство.

## Свойства ядра

- **plugin** - содержит свойства и методы, которые будут унаследованы всеми экземплярами `$.fn.TableEdit` (прототип).
- **callbacks** - содержит отложенные функции, которые будут вызваны в определенный момент всеми экземплярами `$.fn.TableEdit`.
- **init** - содержит функции, которые будут вызваны всеми экземплярами `$.fn.TableEdit` в момент инсталляции.

И тут я полагаю у любого возникает целый ряд вопросов по поводу того, как это все устроено? И самый главный вопрос как этим пользоваться? Я попытаюсь ответить на все по порядку.

Из беглого осмотра кода [ядра](https://github.com/AntonRzevskiy/TableEdit/blob/master/js/core.js) видно, что для каждого из свойств есть свои предопределенные методы. О них сейчас и пойдет речь.

### Методы свойства "init"
```javascript
_init: {
    value: []
},

init: {
    get: function() {
        return this._init;
    },
    set: function( fName ) {
        if( typeof fName == 'function' || this.plugin[fName] && typeof this.plugin[ fName ] == 'function' ) {
            this._init.push(fName);
        }
        else if( Array.isArray(fName) && fName.length > 1 && typeof fName[0] == 'function' || Array.isArray(fName) && fName.length > 1 && this.plugin[ fName[0] ] && typeof this.plugin[ fName[0] ] == 'function' ) {
            this._init.splice( fName[1], 0, fName[0] );
        }
    }
}
```
Первое что бросается в глаза это то, что свойство хранилище `_init` это массив, а сеттер открытого свойства `init` имеет два подозрительно сложных условия.

Первая условная конструкция проверяет является ли добавляемое какой нибудь функцией или методом объекта `plugin` и если да то добавляет эту функцию в массив. Просто не правда ли? Это значит, что мы можем использовать следующий код:
```javascript
$.TableEdit.plugin = {
    newMethod: function() {
        console.log( this.newProperty );
    },
    newProperty: 'some'
};

$.TableEdit.init = 'newMethod';
```
или:
```javascript
$.TableEdit.plugin = {
    newProperty: 'some'
};

$.TableEdit.init = function() {
    console.log( this.newProperty );
};
```
Хочу обратить внимание, что контекстом является объект `$.TableEdit.plugin`, пока не будем вдаваться в подробности, а просто скажу, что это основной контекст выполнения! Перейдем ко второй условной конструкции, которая выглядит более впечатляюще. Её задача состоит в том, что бы проверить является ли, передаваемое массивом по крайней мере из двух элементов и первый элемент должен быть функцией или методом объекта `$.TableEdit.plugin`. Зачем это? Рассмотрим следующий код:
```javascript
$.TableEdit.plugin = {
    methodFoo: function() {
        console.log( this.property);
    },
    property: 'some'
};

$.TableEdit.init = 'methodFoo';

$.TableEdit.plugin = {
    methodBar: function() {
        this.property = 'some new';
    }
};

$.TableEdit.init = 'methodBar';
```
Массив `$.TableEdit.init` выглядит сейчас так - `['methodFoo','methodBar']`. И тут мы понимаем, что неплохо бы было свойство `property` скопировать в свойство `oldProperty` до перезаписи. Конечно можно переписать код, но мы можем поступить иначе:
```javascript
$.TableEdit.init = [function() {
    this.oldProperty = this.property;
},1];
```
Вторым индексом устанавливается приоритет выполнения функции, чем больше будет число тем меньше приоритет. И теперь, массив `$.TableEdit.init` будет выглядеть следующим образом - `['methodFoo',function(),'methodBar']`, что обеспечит копирование свойства до его перезаписи. Изящно не правда ли?

### Предустановленные методы объекта "plugin"
#### doAction:
```javascript
doAction: function( name, args, context ) {
    var callbacks = $.TableEdit.callbacks;
    if( callbacks[name] && callbacks[name].length ) {
    for(var i = 0; i < callbacks[name].length; i++ ) {
        var fn = callbacks[name][i],
            res = fn.apply((context || this),[args,callbacks[name],i,name]);
            if(!res) break;
        }
    }
},
```
**doAction** - выполняет поиск в объекте `$.TableEdit.callbacks` по параметру `name`. Сам объект `callbacks` будет рассмотрен позже, скажу лишь, что `$.TableEdit.callbacks` это объект внутри которого хранятся массивы, внутри которых находятся функции. Основной задачей метода `doAction` можно считать выполнение функций из массива `$.TableEdit.callbacks[name]` с передачей для них определенных аргументов. Второстепенная задача проверить результат выполненной функции, и в случае ошибки остановить выполнение последующих функций. 

Функция `doAction` принимает три аргумента: _имя искомой функции_, _аргументы для искомой функции_ и _контекст выполнения для найденной функции_. Поскольку `doAction` вызывает другую функцию, для нее передаются аргументы: _аргументы_, _ссылка на массив_ `$.TableEdit.callbacks[name]`, _приоритет выполняемой функции_ и сам _параметр_ `name`.

Когда это будет полезно? Те, кто знаком с понятием колбек в программировании, не нуждаются в комментарии, а для остальных есть ссылка на [википедию - callback](https://ru.wikipedia.org/wiki/Callback_(программирование)). Простой пример:
```javascript
$.TableEdit.plugin = {
    _methodFoo: function() {
        var tmp = {
            'property': this.property
        };
        this.doAction('methodFooBefore', tmp);
        console.log(tmp.property); // some
    },
    property: 'some'
};
```
В коде выше в методе `_methodFoo`создается закрытый объект `tmp` со свойством `property` в которое копируется значение свойства из объекта `plugin`. Затем, происходит вызов метода `doAction` в который по ссылке передается объект `tmp`. Пока ничего интересного, в консоль будет напечатана строка `some`. Теперь добавим новый код:
```javascript
$.TableEdit.callbacks.methodFooBefore = function(obj) {
    obj.property = 'awesome';
};
```
Поскольку объекты в яваскрипте имеют ссылочный тип, объект `tmp` успешно изменяется функцией обратного вызова и теперь `console.log(tmp.property)` выведет **awesome**. Минусом такого поведения может быть сложно-запутанный код, поведение которого отследить будет очень сложно.

#### doMethod:
```javascript
doMethod: function( method, args ) {
    if( ! this[ method ] ) return;
    var name = method.charAt(0) == '_' ? method.substring(1) : method;
    this.doAction( name + 'Before', args );
    if(this[name + 'Before'] && typeof this[name + 'Before'] == 'function' && this[name + 'Before'](args) == true || !this[name + 'Before']) {
        var result = this[ method ].call( this, args );
    }
    if(this[name + 'After'] && typeof this[name + 'After'] == 'function')
        this[name + 'After'](args);
    this.doAction( name + 'After', args );
    if( result ) return result;
}
```
**doMethod** - выполняет вызов метода из объекта `plugin` по имени и добавляет в вызов установленные колбеки. Параметры для выполняемого метода следует передавать по ссылке. Подробному описанию метода посвящена отдельная [статья](https://github.com/AntonRzevskiy/TableEdit/wiki/doMethod-&-doAction).

#### init:
```javascript
init: function( selector ) {
    var arrInit = $.TableEdit.init;
    if( arrInit.length ) {
        for(var i = 0; i < arrInit.length; i++ ) {
            try {
                this[ arrInit[ i ] ].apply(this,[selector,arrInit,i]);
            } catch (e) {
                arrInit[ i ].apply(this,[selector,arrInit,i]);
            }
        }
    }
}
```
**init** - инициализирует работу плагина, можно сказать, что с него начинается работа. Метод подгружает массив `$.TableEdit.init`, о котором говорилось выше и поочередно вызывает функции находящиеся в нем. Контекстом выполнения для функций устанавливается объект `$.TableEdit.plugin`, также передаются три аргумента - _селектор_ (контекст вызова функции `$.fn.TableEdit`), _ссылка на массив_ `$.TableEdit.init` и _индекс_ приоритета.

### Предустановленные методы объекта "callbacks"

Объект **callbacks** имеет один предустановленный метод **refresh**, который обходит объект переданный в вызов функции или `$.TableEdit.plugin` для установки возможных колбеков.

#### refresh:
```javascript
    var obj = object || $.TableEdit.plugin;
    var recent = [];
    for( var method in obj ) {
        if( method.charAt(0) == '_' && typeof obj[method] == 'function' ) {
            if(! $.TableEdit.callbacks[method + 'Before'] ) {
                (function( method ) {
                    Object.defineProperty($.TableEdit.callbacks, method + 'Before', {
                        value: []
                    });
                })(method);
            }
            if(! $.TableEdit.callbacks[method.substring(1) + 'Before'] ) {
                (function( method ) {
                    Object.defineProperty($.TableEdit.callbacks, method.substring(1) + 'Before', {
                        get: function() {
                            return this[method + 'Before'];
                        },
                        set: function( callback ) {
                            if( typeof callback == 'function' ) {
                                this[method + 'Before'].push(callback);
                            }
                            else if( Array.isArray(callback) && callback.length > 1 && typeof callback[0] == 'function' ) {
                                this[method + 'Before'].splice( callback[1], 0, callback[0] );
                            }
                        }
                    });
                    recent.push( method.substring(1) + 'Before' );
                })(method);
            }
            if(! $.TableEdit.callbacks[method + 'After'] ) {
                (function( method ) {
                    Object.defineProperty($.TableEdit.callbacks, method + 'After', {
                        value: []
                    });
                })(method);
            }
            if(! $.TableEdit.callbacks[method.substring(1) + 'After'] ) {
                (function( method ) {
                    Object.defineProperty($.TableEdit.callbacks, method.substring(1) + 'After', {
                        get: function() {
                            return this[method + 'After'];
                        },
                        set: function( callback ) {
                            if( typeof callback == 'function' ) {
                                this[method + 'After'].push(callback);
                            }
                            else if( Array.isArray(callback) && callback.length > 1 && typeof callback[0] == 'function' ) {
                                this[method + 'After'].splice( callback[1], 0, callback[0] );
                            }
                        }
                    });
                    recent.push( method.substring(1) + 'After' );
                })(method);
            }
        }
    }
    return {
        recent: recent,
        eachCallback: function( fn, context ) {
            for( var i = 0, length = this.recent.length; i < length; i++ ) {
                fn.call((context || this), this.recent[i]);
            }
        }
    }
}
```
Метод **refresh** пытается обнаружить недостающие колбеки среди методов передаваемого объекта, начинающиеся с сивола нижнего подчеркивания. На основе этих методов создаются два колбека _Before_ и _After_. Дополнить объект `$.TableEdit.callbacks` своим собственным событием можно без особого труда. Для этого можно использовать следующий код:
```javascript
Object.defineProperties($.TableEdit.callbacks, {
    _myCustomAction: {
        value: []
    },
    myCustomAction: {
        get: function() {
            return this._myCustomAction;
        },
        set: function( callback ) {
            if ( typeof callback == 'function' ) {
                this._myCustomAction.push(callback);
            }
            else if( Array.isArray(callback) && callback.length > 1 && typeof callback[0] == 'function' ) {
                this[method + 'After'].splice( callback[1], 0, callback[0] );
            }
        }
    },
});
```
Код выше, создает колбек `myCustomAction`, который можно будет вызвать из любого метода в объекте `$.TableEdit.plugin` или другого колбека.

Метод _refresh_ возвращает объект:
* **recent** - содержит массив последних добавленных колбеков.
* **eachCallback** - функция перебирающая новые колбеки. В качестве параметра принимает функцию обратного вызова для каждого колбека. Например:
```javascript
$.TableEdit.plugin = {
    _methodFoo: function( params ) {
        return params.foo;
    },
    _methodBar: function( params ) {
        return params.bar;
    },
};

$.TableEdit.callbacks.refresh().eachCallback(function(callback){
    console.log( callback );
});
```
Этот пример выведет в консоль:
```
methodFooBefore
methodFooAfter
methodBarBefore
methodBarAfter
```