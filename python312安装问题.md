Welcome to the likeadmin_python wiki!
python3.12.3
```
aiofiles==22.1.0
aiomysql==0.1.1
alibabacloud_dysmsapi20170525==2.0.23
alibabacloud_tea_openapi
anyio==3.6.1
async-timeout==4.0.2
click==8.1.3
colorama==0.4.5
commonmark==0.9.1
cos-python-sdk-v5==1.9.22
databases==0.6.1
Deprecated==1.2.13
fastapi==0.85.0
fastapi-cache2==0.1.9
fastapi-pagination==0.10.0
# greenlet==1.1.3.post0
h11==0.14.0
# httptools==0.5.0
idna==3.4
Jinja2==3.1.2
MarkupSafe==2.1.1
optionaldict==0.1.2
oss2==2.16.0
# pendulum==2.1.2
psutil==5.9.3
pydantic==1.10.2
Pygments==2.13.0
PyMySQL==1.0.2
python-dateutil==2.8.2
python-dotenv==0.21.0
python-multipart==0.0.5
pytz==2022.5
pytzdata==2020.1
# PyYAML==6.0
qiniu==7.9.0
redis==4.4.0rc2
rich==12.6.0
shellingham==1.5.0
six==1.16.0
sniffio==1.3.0
SQLAlchemy==1.4.41
starlette==0.20.4
tencentcloud-sdk-python==3.0.841
typer==0.6.1
typing-extensions==4.4.0
ua-parser==0.16.1
user-agents==2.2.0
# uvloop==0.17.0
uvicorn==0.18.3
watchfiles==0.17.0
websockets==10.3
wrapt==1.14.1
wechatpy==1.8.18
```
# python -m pip install --only-binary :all: PyYAML greenlet httptools pendulum

```
(.venv) PS D:\XJCode\likeadmin_python\server> python -m uvicorn asgi:app --port 8000 --reload
INFO:     Will watch for changes in these directories: ['D:\\XJCode\\likeadmin_python\\server']
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     Started reloader process [34076] using WatchFiles
Process SpawnProcess-1:
Traceback (most recent call last):
  File "C:\App\Python312\Lib\multiprocessing\process.py", line 314, in _bootstrap
    self.run()
  File "C:\App\Python312\Lib\multiprocessing\process.py", line 108, in run
    self._target(*self._args, **self._kwargs)
  File "D:\XJCode\likeadmin_python\server\.venv\Lib\site-packages\uvicorn\_subprocess.py", line 76, in subprocess_started
    target(sockets=sockets)
  File "D:\XJCode\likeadmin_python\server\.venv\Lib\site-packages\uvicorn\server.py", line 60, in run
    return asyncio.run(self.serve(sockets=sockets))
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\App\Python312\Lib\asyncio\runners.py", line 194, in run
    return runner.run(main)
           ^^^^^^^^^^^^^^^^
  File "C:\App\Python312\Lib\asyncio\runners.py", line 118, in run
    return self._loop.run_until_complete(task)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\App\Python312\Lib\asyncio\base_events.py", line 687, in run_until_complete
    return future.result()
           ^^^^^^^^^^^^^^^
  File "D:\XJCode\likeadmin_python\server\.venv\Lib\site-packages\uvicorn\server.py", line 67, in serve
    config.load()
  File "D:\XJCode\likeadmin_python\server\.venv\Lib\site-packages\uvicorn\config.py", line 479, in load
    self.loaded_app = import_from_string(self.app)
                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "D:\XJCode\likeadmin_python\server\.venv\Lib\site-packages\uvicorn\importer.py", line 21, in import_from_string
    module = importlib.import_module(module_str)
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\App\Python312\Lib\importlib\__init__.py", line 90, in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "<frozen importlib._bootstrap>", line 1387, in _gcd_import
  File "<frozen importlib._bootstrap>", line 1360, in _find_and_load
  File "<frozen importlib._bootstrap>", line 1331, in _find_and_load_unlocked
  File "<frozen importlib._bootstrap>", line 935, in _load_unlocked
  File "<frozen importlib._bootstrap_external>", line 995, in exec_module
  File "<frozen importlib._bootstrap>", line 488, in _call_with_frames_removed
  File "D:\XJCode\likeadmin_python\server\asgi.py", line 1, in <module>
    from like.app import create_app
  File "D:\XJCode\likeadmin_python\server\like\app.py", line 3, in <module>
    from fastapi import FastAPI, Depends
  File "D:\XJCode\likeadmin_python\server\.venv\Lib\site-packages\fastapi\__init__.py", line 7, in <module>
    from .applications import FastAPI as FastAPI
  File "D:\XJCode\likeadmin_python\server\.venv\Lib\site-packages\fastapi\applications.py", line 15, in <module>
    from fastapi import routing
  File "D:\XJCode\likeadmin_python\server\.venv\Lib\site-packages\fastapi\routing.py", line 21, in <module>
    from fastapi import params
  File "D:\XJCode\likeadmin_python\server\.venv\Lib\site-packages\fastapi\params.py", line 4, in <module>
    from pydantic.fields import FieldInfo, Undefined
  File "D:\XJCode\likeadmin_python\server\.venv\Lib\site-packages\pydantic\__init__.py", line 2, in <module>
    from . import dataclasses
  File "D:\XJCode\likeadmin_python\server\.venv\Lib\site-packages\pydantic\dataclasses.py", line 52, in <module>
    from typing_extensions import dataclass_transform
  File "D:\XJCode\likeadmin_python\server\.venv\Lib\site-packages\typing_extensions.py", line 1167, in <module>
    class TypeVar(typing.TypeVar, _DefaultMixin, _root=True):
TypeError: type 'typing.TypeVar' is not an acceptable base type
```