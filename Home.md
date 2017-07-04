Welcome to the EPICS-forward_epics_to_kafka wiki!

## CMAKE bat file

```
# Set the EPICS env vars needed by cmake
set EPICS_HOST_ARCH=windows-x64-debug
set EPICS_BASE=C:\Instrument\Apps\EPICS\base\master
set EPICS_MODULES_PATH=C:\Instrument\Apps\EPICS\support\EPICS_V4\master

set PCRE_BASE=C:\Instrument\Apps\EPICS\support\pcre\master
set RDKAFKA_BASE=C:\Instrument\Apps\EPICS\support\librdkafka\master
set FLATBUF_BASE=C:\Instrument\Apps\EPICS\support\flatbuffers\master
set RAPIDJSON_BASE=C:\Instrument\Apps\EPICS\libraries\master\rapidjson\
set FMT_BASE=C:\Instrument\Apps\EPICS\libraries\master\fmt

mkdir _build
cd _build
"c:\Program Files\CMake\bin\cmake.exe" .. -G "Visual Studio 14 2015 Win64" -DFLATBUFFERS_INCLUDE_DIR=%FLATBUF_BASE%\include -DFLATBUFFERS_FLATC_EXECUTABLE=%FLATBUF_BASE%\bin\%EPICS_HOST_ARCH%\flatc.exe -DRDKAFKA_INCLUDE_DIR=%RDKAFKA_BASE%\include -DRDKAFKA_LIBRARIES=%RDKAFKA_BASE%\lib\%EPICS_HOST_ARCH%\rdkafka.lib -DPCREX_INCLUDE_DIRS=%PCRE_BASE%\include -DPCREX_LIBRARIES=%PCRE_BASE%\lib\%EPICS_HOST_ARCH%\pcre.lib -DRAPIDJSON_INCLUDE_DIR=%RAPIDJSON_BASE%\include -DFMT_INCLUDE_DIR=%FMT_BASE% -DFMT_SRC=%FMT_BASE%\fmt\format.cc

cd ..
```
