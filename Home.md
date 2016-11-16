Welcome to the test wiki!

@echo off

set IFNAME="ローカル エリア接続"

REM Bポート用固定IP,サブネットマスク,GW
set IP=XXX.XXX.XXX.XXX
set MASK=255.255.255.0
set GW=XXX.XXX.XXX.XXX

REM echo 接続ポートを"A"か"B"で入力してください。
REM :START
REM set /p INP="  [A]:TIS_NT(DHCP) [B]:開発LAN(固定IP) >"
REM IF "%INP%"=="A" goto DHCP
REM IF "%INP%"=="a" goto DHCP
REM IF "%INP%"=="B" goto ETHERNET
REM IF "%INP%"=="b" goto ETHERNET
REM echo ------------------------------
REM echo A or B を入力してください
REM echo ------------------------------
REM goto START

REM ポート確認用アドレス(Aポート:DHCPサーバ, Bポート:開発サーバ)
set A_IP=XXX.XXX.XXX.XXX
set B_IP=XXX.XXX.XXX.XXX

FOR /f "DELIMS=" %%A IN ('ping -n 1 -w 1000 %IP%') DO (IF "%%A" EQU "ラウンド トリップの概算時間 (ミリ秒):" goto B_SETTING_NOW)

:A_SETTING_NOW

FOR /f "DELIMS=" %%A IN ('ping -n 1 -w 1000 %A_IP%') DO (IF "%%A" EQU "ラウンド トリップの概算時間 (ミリ秒):" goto A_PORT_A_SETTING)

:B_PORT_A_SETTING
netsh interface ipv4 set address name=%IFNAME% static %IP% %MASK% %GW% 1
set RESULT_MESSAGE=Bポート用アドレスへの変更が完了しました。
REM 切替完了確認
REM ping -n 1 %B_IP%
REM IF "%ERRORLEVEL%"=="1" echo PING失敗！！
goto END


:A_PORT_A_SETTING
set RESULT_MESSAGE=既にAポート用アドレスに設定されています。
goto SET_PROXY



:B_SETTING_NOW

FOR /f "DELIMS=" %%A IN ('ping -n 1 -w 1000 %B_IP%') DO (IF "%%A" EQU "ラウンド トリップの概算時間 (ミリ秒):" goto B_PORT_B_SETTING)

:A_PORT_B_SETTING
netsh interface ipv4 set address name=%IFNAME% dhcp
netsh interface ipv4 set dnsservers name=%IFNAME% dhcp
set RESULT_MESSAGE= Aポート用アドレスへの変更が完了しました。
REM 切替完了確認
REM ping -n 1 P2fsvt01
REM IF "%ERRORLEVEL%"=="1" echo PING失敗！
goto SET_PROXY

:B_PORT_B_SETTING
set RESULT_MESSAGE=既にBポート用アドレスに設定されています。
goto END


:SET_PROXY
reg add    "HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Internet Settings" /f /v ProxyEnable /t reg_dword /d 1
reg add    "HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Internet Settings" /f /v ProxyServer /t reg_sz /d tkyproxy.intra.tis.co.jp:8080
reg add    "HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Internet Settings" /f /v ProxyOverride /t reg_sz /d "192.168.*.*;11.193.*.*;192.175.*.*;172.19.*.*;localhost;<local>"
reg delete "HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Internet Settings" /f /v AutoConfigURL

:END
ipconfig
echo.
echo -----------------------------------------
echo %RESULT_MESSAGE%
echo -----------------------------------------
echo.
pause
