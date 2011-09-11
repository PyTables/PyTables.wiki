Info kindly provided by Francesc:

```rst
El que jo he fet:

1 - He pres la versio ISO  de VS 2008 (NO de 2010):

    http://www.microsoft.com/express/Downloads/

2 - He instal-lat VC ++ (els altres no fan falta)

3 - He pres el Windows SDK 7 for windows 7:

http://msdn.microsoft.com/en-us/windows/dd146047.aspx

4 - i l'he instal-lat.

5 - Aleshores, START Menu -> Microsoft Windows SDK v7.0 -> Visual Studio
Registration -> Windows SDK Configuration Tool

6 - Selectiona el SDK version 7.0 en la combo box que apareix i fes Make
Current.

7 - Despres pot executar el shortcut que hi ha a C:\Program Files
(x86)\Microsoft Visual Studio 9.0\VC\bin\ i que es diu Visual Studio x64
Win64 (jo estic en 64 bit, si estas en 32 deuras de prendre el cross
compiler).


8 - Alrenativament, els punts 6 i 7 podrien resoldre amb el meu .bat que
jo cride des de el prompt. La primera llinea no et fa falta si ja has
fet el punt 6.

rem Next line is needed just once
call "C:\Program Files\Microsoft
SDKs\Windows\v7.0\Setup\WindowsSdkVer.exe" -version:v7.0
call "C:\Program Files (x86)\Microsoft Visual Studio
9.0\VC\bin\vcvars64.bat"
set PATH=C:\Python26;C:\Python26\Scripts;%PATH%
set QMAKESPEC=win32-msvc2008
set QTDIR=C:\Qt\qt-everywhere-opensource-src-4.6.2
set PATH=%QTDIR%\LIB;%QTDIR%\BIN;%PATH%

Com t'he dit, jo estic en 64 bit. Si tu estas en 32, deuras prendre el
cross compiler.

Si estas amb python 2.6, disutils ja te pren el bon compilador:  "python
setup.py build" i tot va com la seda.
```