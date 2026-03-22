> Я буду использовать [MT Manager 2](https://mt2.cn/download/). (первая гиперссылка на сайте). Но ты можешь использовать любой другой инструмент, который умеет работать с APK.
> Сначала лучше почитать [про гаджет здесь](https://frida.re/docs/gadget/), а потом переходить к чтению этой странички.

## Инжектим Frida Gadget

Первое, это сам апк. Скачайте его где нибудь, например, с https://www.apkmirror.com/.

Второе, нужно скачать сам Gadget.
Его нужно скачивать с https://github.com/frida/frida/releases. Чем новее версия, тем больше поддержка новых версий Android.

> Если ты, такой умный, захочешь обновить гаджет клиента какого нибудь давнего года, то спешу тебя огорчить: скорее всего, тот скрипт, который ты успешно спиздил< нихуя не будет работать, так как большинство методов из класса Memory перенеслись в класс NativePointer.

Нам именно нужен
frida-gadget-x.x.x.x-android-arm.so.xz и frida-gadget-x.x.x.x-android-arm64.so.xz. Но сначала их надо разархивировать.

Теперь, в MT Manager 2, открой свой APK файл. Потом открой classes.dex и выбери Dex+. Теперь нажми на Search и впиши в поиск loadlibrary. Нажми на самый последний результат, и оно покажет что-то типо того:

> smali
```cpp
const-string v0, "g"

.line 5921
invoke-static {v0}, Ljava/lang/System;->loadLibrary(Ljava/lang/String;)V
```

Отлично. Теперь, скопируй этот код и ставь после основного кода.

Замени "g" на название твоей библиотеки (без lib и.so). У тебя должно получится как то так:

> smali
```cpp
const-string v0, "cat"

.line 5921
invoke-static {v0}, Ljava/lang/System;->loadLibrary(Ljava/lang/String;)V
```

Класс!!!!!

Теперь, сохрани изменения и скомпилируй файл. APK не установится, если его не подписать.

Еще надо засунуть библиотеку в одну из папок "libs/", взависимости от архитектуры APK. Формат имени должен быть: `lib*.so`.

Ну и как же без конфига. По желанию, можно создать файл `lib*.config.so` рядом с нашей библиотекой, но звездочка должна быть такая же, как и у библиотеки (libcat.so, libcat.config.so), и ввести это в конфиг:

```json
{
  "interaction": {
    "type": "listen",
    "address": "127.0.0.1",
    "port": 27042,
    "on_port_conflict": "fail",
    "on_load": "wait"
  }
}
```

и ты сможешь подключаться к устройству, как через frida server, но без рут прав, через эту команду:

```bash
$ frida -U -f re.frida.Gadget -l index.js
```

Или можно вписать:

```json
{
  "interaction": {
    "type": "script",
    "path": "somescript.js"
  }
}
```

... и фрида автоматически будет запускать somescript.js.

Больше можно узнать на [официальной странице фриды](https://frida.re/docs/gadget/#listen).

## Делаем небольшой скрипт, (не) байпасим архан?

> v36.218

Следуй [frida JavaScript API](https://frida.re/docs/javascript-api/).

Давайте создадим простой скрипт v36.218, который обходит некоторые защиты.

Начнем с античит функций:

```js
Interceptor.replace(base.add(0x8339F4), new NativeCallback((t) => { // AntiCheat::guard_callback
}, 'void', ['int']))
```

Эта функция дает результат с помощью флагов:
```cpp
int *__fastcall AntiCheat::guard_callback(int a1)
{
  int *result; // r0
  int v2; // r1

  result = (a1 - 1);
  switch ( result )
  {
    case 0u:
      v2 = 1;
      result = &AntiCheat::sm_bFridaAgentInMemory;
      goto LABEL_3;
    case 1u:
      result = AntiCheat::sm_bFridaAgentInMemory;
      if ( AntiCheat::sm_bFridaAgentInMemory == 1 )
        return result;
      v2 = 2;
      result = &AntiCheat::sm_bFridaAgentInMemory;
      goto LABEL_3;
    case 2u:
      v2 = 1;
      result = &AntiCheat::sm_bFridaGadgetInMemory;
      goto LABEL_3;
...
```

Теперь давайте заменим AntiCheat::getAntihackFlags. Эта фукнция делает почти тоже самое.

```js
Interceptor.replace(base.add(0x6B7CD0), new NativeCallback(() => { // AntiCheat::getAntihackFlags
    console.log("called AntiCheat::getAntihackFlags, replaced")
    return 0
}, 'int', []))
```

Нет смысла заменять AntiCheat::hasHackerTools, AntiCheat::isSessionTampered и тому подобные, потому, что они нигде не вызываются. (по крайней мере в v36.218)

Теперь, если мы запустим игру с нашим скриптом... то мы увидим, что оно крашится.

Все это потому, что античит функции вызваны в GameMain::GameMain, но перед этим, есть еще другая проверка. Это фейковый createGameInstance.

Обойти его не так сложно.

> спасибо [петру первому](https://peterr.dev/re/brawl-stars-offline)

Надо просто заменить createGameMain на GameMain::getInstance!
```js
Interceptor.replace(base.add(0x33BCB8), // g_createGameInstance
    base.add(0x2897E4)) // GameMain::getInstance
```

Теперь ничего крашить не будет.