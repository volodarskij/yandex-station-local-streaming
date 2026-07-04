# 3. radio_play: проиграть произвольный URL

Штатные команды Glagol умеют управлять *тем, что Станция уже играет*, но не умеют дать ей **свой** источник. Для этого существует недокументированный проброс — `externalCommandBypass` с protobuf-сообщением `radio_play` внутри. Изначально этот механизм обслуживает встроенное «Радио», поэтому Станция охотно принимает любой URL, похожий на радиопоток.

## Структура команды

Снаружи — обычное Glagol-сообщение (док 02):

```json
{
  "conversationToken": "...",
  "id": "<uuid>",
  "sentTime": 1750000000000,
  "payload": {
    "command": "externalCommandBypass",
    "data": "<base64(protobuf)>"
  }
}
```

Внутри `data` — protobuf-сообщение из двух строковых полей:

| Поле | Тип | Содержимое |
|------|-----|-----------|
| 1 | string | `"radio_play"` |
| 2 | string | JSON с параметрами (ниже) |

JSON поля 2:

```json
{
  "streamUrl": "http://192.168.1.19:8888/stream.mp3?t=42",
  "force_restart_player": true,
  "title": "Название трека",
  "subtitle": "Исполнитель"
}
```

- `streamUrl` — HTTP (не HTTPS) URL в локальной сети. Требования к потоку — [док 04](04-http-stream.md).
- `force_restart_player: true` — обязательно: без него Станция может проигнорировать команду, если её плеер уже что-то делает.
- `title` / `subtitle` — то, что Станция отобразит и скажет по «Алиса, что играет».

## Protobuf вручную (одно сообщение — без библиотек)

Это единственное protobuf-сообщение во всём протоколе, поэтому кодек проще написать руками, чем тянуть библиотеку. Оба поля — LEN-delimited строки: `байт тега = (номер_поля << 3) | 2`, затем varint-длина, затем UTF-8.

### Node.js

```js
function varint(n) {
  const out = [];
  while (n > 127) { out.push((n & 0x7f) | 0x80); n >>>= 7; }
  out.push(n);
  return Buffer.from(out);
}

function field(tag, str) {
  const data = Buffer.from(str, 'utf-8');
  return Buffer.concat([Buffer.from([(tag << 3) | 2]), varint(data.length), data]);
}

function radioPlayData(streamUrl, title, subtitle) {
  const params = JSON.stringify({ streamUrl, force_restart_player: true, title, subtitle });
  return Buffer.concat([field(1, 'radio_play'), field(2, params)]).toString('base64');
}
```

### Python

```python
def _varint(n: int) -> bytes:
    out = b''
    while n > 127:
        out += bytes([(n & 0x7F) | 0x80]); n >>= 7
    return out + bytes([n])

def _field(tag: int, s: str) -> bytes:
    data = s.encode()
    return bytes([(tag << 3) | 2]) + _varint(len(data)) + data

def radio_play_data(stream_url: str, title: str, subtitle: str) -> str:
    import base64, json
    params = json.dumps({"streamUrl": stream_url,
                         "force_restart_player": True,
                         "title": title, "subtitle": subtitle})
    return base64.b64encode(_field(1, "radio_play") + _field(2, params)).decode()
```

## Остановка

Симметричной `radio_stop` нет — используется обычный `{"command": "stop"}` (док 02).

## Правило «stop → пауза → radio_play»

При смене потока (новый трек, seek) надёжная последовательность:

1. `stop`;
2. **пауза ~100 мс** — Станции нужно время закрыть старое HTTP-соединение и убить плеер;
3. `radio_play` с **новым** URL (см. stream-токены в [док 04](04-http-stream.md#stream-токены)).

Без паузы и без смены URL Станция периодически «залипает» на старом соединении. Никогда не переиспользуйте URL, по которому уже был отдан оборванный/недокачанный ответ — Станция копит для него состояние ретраев ([док 06](06-pitfalls.md)).
