# FreeRTOS System Monitor — NUCLEO-F767ZI

Real-time multitasking demo on STM32F767ZI (ARM Cortex-M7 @ 216 MHz) using FreeRTOS.

## Hardware
- **Board:** ST NUCLEO-F767ZI — no external components needed
- **LEDs:** LD1 Green (PB0), LD2 Blue (PB7)
- **Button:** B1 User Button (PC13)
- **UART:** USART3 @ 115200 baud via ST-Link Virtual COM Port

## FreeRTOS Concepts Demonstrated

| Concept | API Used |
|---|---|
| Task creation | `xTaskCreate()` |
| Inter-task messaging | `xQueueCreate()`, `xQueueSend()`, `xQueueReceive()` |
| Shared resource protection | `xSemaphoreCreateMutex()`, `xSemaphoreTake()`, `xSemaphoreGive()` |
| Preemptive timing | `vTaskDelay()` |

## Tasks

| Task | Priority | Function |
|---|---|---|
| GreenLED_Task | 2 | Blinks LD1 every 500 ms; sends tick count to queue |
| DisplayTask | 1 | Receives from queue; prints events via mutex-protected UART |
| ButtonTask | 3 | Polls B1; toggles LD2 and sends button event on press |

## Serial Output (115200 baud)
```
=== FreeRTOS on NUCLEO-F767ZI ===
[Button  ] Task started — monitoring B1 (blue button)
[GreenLED] Task started — blinking every 500ms
[Display ] Task started — waiting for events
[Display ] Tick: 500 ms  (0.5 sec elapsed)
[Display ] Tick: 1000 ms (1.0 sec elapsed)
[Display ] *** BUTTON PRESSED — event received ***
```

## Build Environment
- STM32CubeIDE 1.16.1
- STM32CubeF7 HAL firmware
- FreeRTOS via CMSIS-RTOS V2 middleware (enabled in .ioc)

## Bug Fixed During Development
`DisplayTask` was double-acquiring `uartMutex` — once directly, then again inside `UART_Print()`. Since FreeRTOS mutexes are non-recursive by default, the second take timed out and silently dropped button press output. Fixed by removing the redundant outer lock and calling `UART_Print()` directly.

## Author
William Castro — github.com/castro-william
