1）s132_nrf52_1.0.0-3.alpha_softdevice.hex 使用这个hex

2）然后在keil里下载ble_app_uart  

3）下载最新的nRF Master 软件

4）PC端波特率为38400

`static void uart_init(void)

{
    uint32_t                     err_code;
    const app_uart_comm_params_t comm_params =
    {
        RX_PIN_NUMBER,
        TX_PIN_NUMBER,
        RTS_PIN_NUMBER,
        CTS_PIN_NUMBER,
        APP_UART_FLOW_CONTROL_ENABLED,
        false,
        UART_BAUDRATE_BAUDRATE_Baud38400
    };
`