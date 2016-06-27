# Настройка проекта
Есть несколько вариантов подключения библиотек к Qt проекту. Первый самый простой - не использовать qmake. CMake прекрасно справляется с поиском пакетов, в том числе реализованных не на cmake. Но если вам не дают использовать нормальные средства сборки и проект обязан быть собран с помощью qmake, то вот пара способов как это сделать

## Непосредственное указание в проекте путей и библиотек.
Для библиотек под win характерно наличие версии и признака `d` (для отладки). Под unix этого нет. Чтобы не было конфликтов можно настроить проект так:
В среде сборки задать переменные (`CMAKE_INSTALL_PREFIX` помните? Или куда вы это перенесли?)
Присвоено `OPENCV_INCLUDE_DIR` значение c:/Qt/opencv2.4.11/include
Присвоено `OPENCV_MINGW_DIR` значение C:/Qt/opencv2.4.11/x64/mingw
В `PATH` дописать `c:\Qt\opencv2.4.11\x64\mingw\bin;`

Тогда в .pro можно лаконично оформить подключение

```
INCLUDEPATH += $$(OPENCV_INCLUDE_DIR)

LIBS += -L$$(OPENCV_MINGW_DIR)/lib

win32:CONFIG(release, debug|release):{
    SUFFIX = 2411
}
else:win32:CONFIG(debug, debug|release):{
    SUFFIX = 2411d
}
else:unix:{
    SUFFIX =
}

LIBS += -lopencv_core$${SUFFIX} \
        -lopencv_highgui$${SUFFIX} \
        -lopencv_objdetect$${SUFFIX} \
        -lopencv_imgproc$${SUFFIX} \
        -lopencv_features2d$${SUFFIX} \
        -lopencv_calib3d$${SUFFIX} \
        -lopencv_contrib$${SUFFIX} \
        -lopencv_nonfree$${SUFFIX} \
        -lopencv_features2d$${SUFFIX} \
        -lopencv_flann$${SUFFIX}
```

Но такой вариант несколько громоздкий. Его можно немного облегчить если не задействовать переменные окружения, а библиотеки скопировать скопировать поближе к проекту.

```
win32:{
#Opencv
    OPENCV_VERSION = 310
    CONFIG(release, debug|release):{
        SUFFIX = $${OPENCV_VERSION}
    }
    CONFIG(debug, debug|release):{
        SUFFIX = $${OPENCV_VERSION}d
    }
    INCLUDEPATH += ../opencv$${OPENCV_VERSION}/include
    LIBS += -L../opencv$${OPENCV_VERSION}/lib

    LIBS += \
        -lopencv_core$${SUFFIX} \
        -lopencv_highgui$${SUFFIX} \
        -lopencv_imgproc$${SUFFIX} \
        -lopencv_imgcodecs$${SUFFIX} \
        -lopencv_videoio$${SUFFIX} \
        -lopencv_calib3d$${SUFFIX} \
}
```

# Использование pkg-config

Использование pkg-config избавляет от необходимости менять файл проекта. Во первых понадобится сам pkg-config. Он присутствует в составе mingw/msys и его можно взять готовым к использованию под win32.

Opencv генерирует файл конфигурации в папку opencv-build\unix-install\opencv.pc. Чтобы его испльзовать достаточно в проекте указать 

```
QT_CONFIG -= no-pkg-config
CONFIG += link_pkgconfig
PKGCONFIG += opencv
```

И всё. И это работает как на win32 так и на других ОС.
