## Начинаем реверс инженеринг.

Чтобы начать реверс инженеринг, тебе нужен дисассемблер.

Самый распространенный в SCRE это IDA Pro.

> Где его скачать - зависит уже от тебя.

## че дальше
*Дальше, я думаю, что ты уже знаком хотя бы с каким либо языком программирования и как они работают. я не профи и вообще сам почти не ебу чо как делат.* << чтобы до меня не докапывались что я дудка (так и есть)

Давайте начнем. Библиотека называется libg.so.

Ты можешь открыть libg.so через IDA Pro, но это будет бесполезно, так как все строки зашифрованны. А почти весь реверс инженеринг на нем и держится!

## Получаем строки.

Получить строки довольно легко.

Тебе просто надо дампнуть библиотеку; можешь использовать [PADumper](https://github.com/BryanGIG/PADumper). Он (наверное) самый простой.

Но он требует рут. Это так, к слову.
> Запусти Brawl Stars, открой PADumper, выбери Brawl Stars, и напиши libg.so в поле библиотеки.
Не забудь поставить галочку на Fix ELF, так как оно (я думаю) нормально так фиксит либку.

Ну вот и все. Теперь можно анализировать либку и находить "оффсеты".

## Анализируем

Ну вообще, анализировать сырую либку не так бесполезно. Вот, к примеру Brawl Stars v36.218. В нем есть дебаг символы (DWARF Info).

Но что же дают эти "дебаг символы"? Названия функций. Самая важная штука, которая позволяет ориентироваться в либке. Но названия там немного сломаны. Их можно починить при помощи скрипта от Primo или от кого он там наследовался данянул вроде (и немного изменен мною):

<img width="499" height="158" alt="File->Script command.." src="https://github.com/user-attachments/assets/fd67a313-ce10-42fe-bd8e-4e787599e4d9" />

```cpp
#include <idc.idc>

static main() {
  auto ea, count;
  count = 0;
  
  for (ea = get_next_func(0); ea != BADADDR; ea = get_next_func(ea)) {
    auto func_name = GetFunctionName(ea);
    
    if (func_name[0] == "Z") {
      auto new_name = "_" + func_name;
      MakeName(ea, new_name);
      count = count + 1;
    }
  }
  msg(sprintf("Renamed %d functions successfully!\n", count));
}
```

(или, чуть побыстрее вариант на питоне (потому что idc говно)):
```python
import idautils
import idc

def main():
    count = 0
    
    for ea in idautils.Functions():
        func_name = idc.get_func_name(ea)
        
        if func_name and func_name.startswith('Z'):
            new_name = "_" + func_name
            idc.set_name(ea, new_name)
            count += 1
            
    print(f"Renamed {count} functions successfully!")

if __name__ == "__main__":
    main()
```

и названия функций

![before](https://github.com/user-attachments/assets/e929247b-c803-42cd-8c9a-dfc4434374f9)

превратятся в

![after](https://github.com/user-attachments/assets/92986348-44d8-4ccd-a077-5aaf5479530b)


К сожалению, эта версия все еще имеет xor шифрование строк. Но я оставлю ссылочку на дамп этой библиотеки. (arm32). https://mega.nz/file/e3AB3YqQ#Z1y4M-9rlUvA274IZgvKuqeq2k17Zj5EHu5SxqZMQXY)
> Кстати, при дампе v36.218 дебаг символы испарятся. Наверное, это из-за этого, что опция 'Fix ELF' пересобирает .so файл. ну или я там надудничал сори
## Находим структуру сообщений

Чтобы найти структуру сообщений, надо сначало найти ее VFTable (virtual function table) через IDA Pro.

Давайте найдем... например.. сообщение [10116](https://github.com/PeterHackz/documentations/wiki/%233-brawl-stars-messages-ids), ResetAccountMessage. в IDA Pro, в разделе Search, нажми Search immediate value, также должна стоять галочка рядом с Find all occurrences и в поле ввода введи айди сообщения.

![search result](https://github.com/user-attachments/assets/f40b418c-6c87-44e2-9703-48ffbc919105)

Вон оно, самое первое!

```cpp
int sub_52C760()
{
  return 10116;
}
```

Итак, мы в методе ::getMessageType. Давайте передем к xref:

![message in memory](https://github.com/user-attachments/assets/591a548f-78ef-41d2-89f8-6566c736875f)

Мы видим функции (методы) в памяти. Они расположены также, как и в других сообщениях, поэтому давайте добавим немного комментариев:

```assembly
LOAD:008DA2E4                 DCD sub_7ACD5C          ; PiranhaMessage::~PiranhaMessage
LOAD:008DA2E8                 DCD sub_754E78          ; ::~
LOAD:008DA2EC                 DCD sub_90264           ; ::encode
LOAD:008DA2F0                 DCD sub_D206C           ; ::decode
LOAD:008DA2F4                 DCD sub_712BAC          ; ::getServiceNodeType
LOAD:008DA2F8                 DCD sub_52C760          ; ::getMessageType
LOAD:008DA2FC                 DCD sub_6774D8          ; PiranhaMessage::getMessageTypeName
LOAD:008DA300                 DCD sub_218B54          ; ::destruct
```

Нам нужен именно ::encode или ::decode, но лучше всего подойдет ::encode.
Реальная разница в том, что ::encode использует методы записи, а ::decode использует методы чтения.

Давайте откроем ::encode.

```cpp
int __fastcall sub_90264(int a1)
{
  nullsub_50();                                 // это PiranhaMessage::encode
  return sub_25E70C(a1 + 8, *(_DWORD *)(a1 + 80));
}
```

И мы видим, что для записи используется один метод - sub_25E70C. Давайте представим, что путем крутых реверс штучек, мы выяснили, что это -ByteStream::writeInt (и не посмотрели на скрипты других людей!!!!). Ну и вот, структура этого сообщения - записывание числа.

## Непонятные смещения в структуре
Представим, что вы, такие крутые, решили пореверсить структуру OwnHomeDataMessage, но вот незадача: вместо функций вызывается смещение объекта! Например:
```cpp
(*(*ChecksumEncoder + 64))(ChecksumEncoder, *LogicDailyData);
(*(*ChecksumEncoder + 64))(ChecksumEncoder, *(LogicDailyData + 4));
(*(*ChecksumEncoder + 64))(ChecksumEncoder, *(LogicDailyData + 8));
(*(*ChecksumEncoder + 64))(ChecksumEncoder, *(LogicDailyData + 12));
(*(*ChecksumEncoder + 64))(ChecksumEncoder, *(LogicDailyData + 16));
(*(*ChecksumEncoder + 64))(ChecksumEncoder, *(LogicDailyData + 20));
(*(*ChecksumEncoder + 64))(ChecksumEncoder, *(LogicDailyData + 24));
```

Вот ChecksumEncoder + 64 - это само смещение на функцию, LogicDailyData + 4(+ 8, + 12 и так далее) - это смещение ByteStream, откуда начинать записывать данные.

Чтобы далеко не бегать, вот вам смещения и что они значат:
| Смещение |      Функция       |
|----------|--------------------|
| 28       | writeString()      |
| 32       | writeBoolean()     |
| 36       | writeInt()         |
| 64       | writeVInt()        |
| 72       | writeLong()        |
| 88       | writeLogicLong()   |