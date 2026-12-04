# RL78／F13 Custom Transfer 參考目標

[繁體中文](README.zh-TW.md) | [English](README.md)

此 CS+ 專案是 PC Tool 非破壞性 `Custom Transfer` workflow 的第一個 target-side 參考實作，用來驗證完整 PC → F24 Host → CAN → MCU Device 的 request／response 路徑，不擦除或寫入 Flash。

## 公開範例

- [此 CAN Transfer benchmark](https://github.com/released/RL78_F13_CAN_Transfer)
- [CAN Boot 專案](https://github.com/released/RL78_F13_Boot_loader_CAN)
- [配對 CAN App 專案](https://github.com/released/RL78_F13_Boot_loader_CAN_app)
- [Tool 與 Bridge 操作指南](https://released.github.io/slide_simple_renesas_isp_tool/)
- [Boot／App 移植指南](https://released.github.io/slide_boot_loader_for_RL78/#boot-app-porting)

Transfer 是獨立的非破壞性通訊測試，不是 Boot／App 更新映像。韌體更新需取得配對 Boot 與 App，依 repository 名稱放在同一上層目錄；詳見移植指南。

## UART 比對 trace

`can_transfer_config.h` 中的 `CAN_TRANSFER_UART_TRACE_ENABLE` 預設為 `1`。目標從 RX FIFO 取出 CAN request 時列印一行，response 被 CAN TX driver 接受後再列印一行，格式如下：

```text
TRACE CT RX id=0x710 dlc=8 data=[A5 01 01 02 12 34 56 78] seq=1 command=0x02 crc=OK
TRACE CT TX id=0x711 dlc=8 data=[5A 01 01 02 12 34 56 9A] seq=1 command=0x02 crc=OK
```

上述最後的 CRC bytes 僅為範例。每行包含完整八個 bytes 的 frame，不只是三個 command payload bytes。

Trace 由主迴圈的 `CAN_TransferProtocol_Process()` 產生。CAN interrupt handler 不呼叫 `printf`，也不等待 UART。UART0 使用板子的 P15／P16 debug 接線，速率為 115200 baud。

目標啟動時也回報 CAN 初始化結果、channel status、bit rate、request／response IDs、精確 receive filter 與 transceiver standby pin 狀態。正常初始化的輸出如下：

```text
F13 Custom Transfer: UART0 ready; starting CAN
CAN init: OK result=0x0000 channel_status=<raw status>
CAN config: Classical 500K request=0x710 response=0x711 filter=0x710/0x7FF STB=P12_LOW
hardware_init finish
```

- `result=0x0000` 代表初始化成功。測試紀錄保留實際 raw channel status，不與範例占位值比較。
- 第一行在 CAN 初始化之前輸出。缺少此行時應檢查 startup／clock 是否執行，以及 UART0 接線；單靠 CAN timeout 無法判斷是哪一項失敗。

控制器只有一條 standard-data receive rule，使用所設定的 Transfer request ID，路由至 RX FIFO0。Boot control／block IDs 不屬於 Transfer 流量。

CS+ pre-build 檢查本地 Transfer 設定，post-build 讀取實際 map 與 programmer MOT，檢查已連結的 filter table。相同檢查也可在不連接板子時執行：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\verify_transfer_filter.ps1 -CheckImage
```

CAN error ISR 僅擷取並清除硬體旗標。主迴圈之後才解碼並彙總輸出，重複旗標合併，每 250 ms 最多一次，例如：

```text
TRACE CT CAN_ERROR flags=0x0403 decoded=[ BUS_ERROR ERROR_WARNING ACK_ERROR ]
```

Discovery timeout 時，可依這些輸出區分初始化、bus 與 protocol 問題：

- `CAN init: FAIL` 表示 discovery 不可能成功。變更 filter 或 protocol 設定前，先記錄數值結果與 channel status。
- 出現 `CAN init: OK` 但沒有 `TRACE CT RX`，代表目標沒有接受有效的 `0x710` frame。檢查 CANH／CANL、共地、transceiver standby、終端電阻，並確認兩端實際都使用 Classical 500K。
- `TRACE CT CAN_ERROR` 提供控制器的 bus／bit／form／CRC／ACK 狀態，由主迴圈列印，可透過 UART 擷取。
- 有 `TRACE CT RX` 但沒有 `TRACE CT TX`，應檢查目標 protocol 或 TX 處理。兩端 trace 都出現但 PC 沒有 RX，應檢查回傳路徑或 Host receive／filter 設定。

比對擷取流程：

1. 使用 CS+／E2 Lite 安裝此專案，離開 debug，並依板級設定拔除燒錄器。
2. 將 F13 UART0 輸出擷取至文字檔。
3. 在 FirmwareUpgradeTool 選擇 `Custom Transfer`、啟用 `Detailed trace (slower)`、選擇 `Start Log`，再執行 discovery 與 transfer test。
4. 逐筆比對 PC `TRACE CAN TX id=0x710` 與目標 `TRACE CT RX id=0x710`，以及目標 `TRACE CT TX id=0x711` 與 PC `TRACE CAN RX id=0x711`。ID、DLC、完整八個 data bytes、sequence、command 與 CRC 結果須一致。兩端 timestamp 各自計時，不作為比對鍵。

量測 throughput、queue 或 timing stress 時，將 `CAN_TRANSFER_UART_TRACE_ENABLE` 設為 `0` 後重建。115200 baud 的阻塞文字輸出會改變目標主迴圈時序，因此不能放在效能量測路徑中。

## 工程入口

- `custom_func.c` 提供 `hardware_init()` 初始化與 `loop()` 前景服務。應用程式的初始化與前景工作放在這些 callback，保留既有通訊 service 呼叫。
- 所選的 main／startup adapter 管理入口與交接。
- 產生的周邊原始檔留在 `src/`。使用 Code Generator 或 Smart Configurator 後，保留 MTPJ 的來源檔選擇，再重建檢查映像與向量。

## 專案配置與獨立建置

此專案包含自己的來源碼、設定 header 與建置工具，不需要相鄰的 Boot、App 或 Transfer checkout 才能編譯。資料夾名稱須與 `.mtpj` 檔名相符，必要時移除 ZIP 下載附加的尾碼。可在 CS+ 執行 Rebuild，或使用以下本地 PowerShell 入口：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

| 位置 | 責任 |
| --- | --- |
| `custom_func.c` | `hardware_init()` 初始化、`loop()` 週期工作與 runtime orchestration |
| `hal/can` | 此專案使用的 CAN service、controller driver 與 adapter |
| `hal/device` | Device、clock、peripheral 與 CPU handoff APIs |
| `hal/image` | Metadata parser／profile、映像驗證與軟體 CRC |
| `hal/flash` | 所選映像需要的 Flash 存取與 geometry APIs |
| `hal/isp` | Update／Transfer protocol 與 transport APIs |
| 根目錄設定 header | 本地 MCU／Flash、handoff 與通訊契約 |
| `tools` 與根目錄 PowerShell helpers | 本地 metadata／IRQ 產生與已連結映像檢查 |
| `src` | Code Generator 或 Smart Configurator 周邊原始碼 |

- 只有目前 CS+ 專案設定註冊的原始檔會參與連結。
- 產生的 main／vector 實作不得成為第二個有效入口。
- 程式碼產生後，保留 `custom_func.c` callbacks 與所選 startup adapter。

- Boot 與 App 各自持有本地契約。安裝配對映像時，MCU、Flash layout、image format、IRQ ABI、handoff 與通訊設定須相容。
- App release 在 App 專案的 `app_image_config.h` 與 `app_irq_handlers.h` 編輯。重建所選 App 後，重新產生 metadata、vectors、update BIN 與 timing BINs。
- App-only 建置不需要 Boot sources，也不改寫 Boot。選用的合併映像封裝可在 validated Boot artifacts 存在時讀取它們。

## UART0 本機 reset

- 診斷 UART0 使用 115200、8-N-1。Terminal TX 接 Device UART0 RX，兩端共地。
- 傳送 `z` 或 `Z`，由前景迴圈要求一般 MCU reset。
- App 重啟沿用既有 Boot／App 驗證流程。Tool Enter Boot 仍為獨立的更新模式操作。

## 角色與啟動流程

- 角色：Transfer。
- [F13／CAN Boot／App 流程與平台差異](https://released.github.io/slide_boot_loader_for_RL78/architecture.html#boot-flow-f13-can)。
- Transfer 使用自己的 programmer HEX，不進入 Flash 更新路徑。
- Boot 與 App 維持配對的映像及 IRQ 契約。
