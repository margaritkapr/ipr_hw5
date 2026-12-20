# Отчет по ДЗ 5

Я нарешала на **10**

## 4. Готовый инструмент на localhost

- `initialize`:

```
curl -i -X POST http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"hw-client","version":"1.0"}}}'
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 16:09:18 GMT
server: uvicorn
content-type: application/json
content-length: 275
```

- `notifications/initialized`:
```
curl -i -X POST http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'
HTTP/1.1 202 Accepted
date: Sat, 19 Dec 2026 16:10:23 GMT
server: uvicorn
content-type: application/json
content-length: 0
```
- `tools/list`:
```
curl -s -X POST http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```
- `tools/call`:
```
curl -s -X POST http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}' 
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```
- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы: на отсутствие `"required"` внутри скобок, что значит что обязательных аргументов нет. 

## 6. Поиск аудитории на localhost

Код в `starter/`

```
  GNU nano 8.7.1                               tools.py                                        
import json
from pathlib import Path

SCHEDULE = json.loads(Path(__file__).with_name("schedule.json").read_text(encoding="utf-8"))


def ping() -> str:
    """Проверить связь с сервером"""
    return "pong"


def lookup_club_room(club_id: str) -> str:
    """Найти аудиторию клуба по точному идентификатору"""
    for club in SCHEDULE:
        if club["club_id"] == club_id:
            return club["room"]
    return "Клуб не найден"
```
```
  GNU nano 8.7.1                              server.py      
import argparse

import uvicorn
from mcp.server import MCPServer
from mcp.server.transport_security import TransportSecuritySettings
from starlette.responses import JSONResponse

from tools import ping, lookup_club_room

def create_app():
    mcp = MCPServer("Клубное расписание", version="0.1.0")
    mcp.tool()(ping)

    mcp.tool()(lookup_club_room)

    @mcp.custom_route("/healthz", methods=["GET"])
    async def healthz(request):
        return JSONResponse({"status": "ok"})

    return mcp.streamable_http_app(
        stateless_http=True,
        json_response=True,
        max_request_body_size=16384,
        transport_security=TransportSecuritySettings(
            allowed_hosts=["localhost:*", "127.0.0.1:*"],
            allowed_origins=["http://localhost:*", "http://127.0.0.1:*"],
        ),
    )


if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("--host", default="127.0.0.1")
    parser.add_argument("--port", type=int, default=8000)
    args = parser.parse_args()
    uvicorn.run(create_app(), host=args.host, port=args.port, access_log=False)
```

- Вывод тестов:
```
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok
----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```
- Список инструментов после регистрации поиска:
```
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```
- Мои вызовы для `orbit` и `ORBIT` и оба результата:
```
curl -s -X POST http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```
```
curl -s -X POST http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
```

## 8. Контейнер на ВМ
Код в Dockerfile:
```
FROM python:3.14-slim
WORKDIR /app

# TODO: Установите зависимости из requirements.txt
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# TODO: Скопируйте файлы, нужные серверу во время работы, включая расписание
COPY server.py tools.py schedule.json ./

# TODO: Задайте команду запуска сервера так, чтобы он принимал соединения извне контейнера
CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]
```

- Мои команды сборки и запуска:
```
scp -i ~/.ssh/yc_hw server.py tools.py schedule.json requirements.txt Dockerfile margo-81y4@153.51.180.142:~/mcp_server/starter/
ssh -i ~/.ssh/yc_hw margo-81y4@153.51.180.142
sudo docker build -t club-mcp .
sudo docker run -d --name club-mcp -p 127.0.0.1:8000:8000 club-mcp
```
- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:
после команды `sudo docker ps` вывод такой:
```
CONTAINER ID   IMAGE      COMMAND                  CREATED         STATUS         PORTS                      NAMES
fcfd2a284769   club-mcp   "python server.py --…"   7 seconds ago   Up 6 seconds   127.0.0.1:8000->8000/tcp   club-mcp
```
после команды вызова списка инструментов `curl -si http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'`
вывод такой:
```
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 23:09:33 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```
после команды вызова поиска на разных данных вывод такой:
```
curl -si http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 23:11:57 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```
```
curl -si http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"prism"}}}'
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 23:13:13 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"В-305","type":"text"}],"isError":false,"structuredContent":{"result":"В-305"}}}
```
```
curl -si http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"rook"}}}'
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 23:13:39 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"А-112","type":"text"}],"isError":false,"structuredContent":{"result":"А-112"}}}
```
```
curl -si http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"anything"}}}'
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 23:14:26 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```
## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):
я использовала Koda (плагин vs code), сервер развернут в docker контейнере на ВМ yandex cloud, чтобы создать ssh туннель я прописала инструкцию `ssh -N -L 127.0.0.1:18000:127.0.0.1:8000 ~/.ssh/yc_hw margo-81y4@153.51.180.142`, в koda добавила `http://127.0.0.1:18000/mcp` в список серверов. 
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ: скриншоты в файле `dialog.png`
