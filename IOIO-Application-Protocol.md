The IOIO Board uses multiple protocols to communicate with a control device.

There is the hardware protocol layer, ie using the Bluetooth device or a USB connection.

Above that, there will be framing for that protocol - over Bluetooth it uses a UART emulated connection.  Over USB it can use various Android defined protocols.

Above that is the IOIO Application Protocol which allows an application running on the control device to access the pins and commands of the IOIO.  This IOIO Application Protocol does not consist of any framing, all communication packets contain commands and parameters - the length of the parameter data is determined by the command being used.  These protocols are defined in the protocol_defs.h file in the repository. [IOIO Protocol Definitions](https://github.com/ytai/ioio/blob/master/firmware/app_layer_v1/protocol_defs.h).

Many communication packets do not have a response - an application must provide it's own sanity checking to see if commands.  

Language Notes:
Java: In Java, the same method may be called with different numbers of parameters.  In the code below I assume that you have an IOIO object derived from the IOIO interface.  I have only identified the full signature API method and have not included the others.  The pages specific for those methods are a much better source of documentation - the goal here is merely to give a quick reference for the official Java API, followed by references in other languages for how they change.

<table>
<thead>
<tr><td>Firmware Command</td><td>Hex</td><td>Integer</td><td>Parameter Format</td><td>Result Expected</td><td>Documentation</td><td>Java Call</td><td>Javascript Call</td><td>Python Call</td><td>PHP Call</td></tr>
</thead>
<tbody>
<tr><td>HARD_RESET                          <td>0x00</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>ESTABLISH_CONNECTION                <td>0x00</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>SOFT_RESET                          <td>0x01</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>CHECK_INTERFACE                     <td>0x02</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>CHECK_INTERFACE_RESPONSE            <td>0x02</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><tr><td>SET_PIN_DIGITAL_OUT                 <td>0x03</td><td>3</td><td>[Digital I/O](https://github.com/ytai/ioio/wiki/Digital-IO)</td><td>IOIO.openDigitalOutput(int pin,DigitalOutput.Spec.Mode mode, boolean startValue)</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>SET_DIGITAL_OUT_LEVEL               <td>0x04</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>REPORT_DIGITAL_IN_STATUS            <td>0x04</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>SET_PIN_DIGITAL_IN                  <td>0x05</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>REPORT_PERIODIC_DIGITAL_IN_STATUS   <td>0x05</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>SET_CHANGE_NOTIFY                   <td>0x06</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>REGISTER_PERIODIC_DIGITAL_SAMPLING  <td>0x07</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>SET_PIN_PWM                         <td>0x08</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>SET_PWM_DUTY_CYCLE                  <td>0x09</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>SET_PWM_PERIOD                      <td>0x0A</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>SET_PIN_ANALOG_IN                   <td>0x0B</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>REPORT_ANALOG_IN_STATUS             <td>0x0B</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>SET_ANALOG_IN_SAMPLING              <td>0x0C</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>REPORT_ANALOG_IN_FORMAT             <td>0x0C</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>UART_CONFIG                         <td>0x0D</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>UART_STATUS                         <td>0x0D</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>UART_DATA                           <td>0x0E</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>SET_PIN_UART                        <td>0x0F</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>UART_REPORT_TX_STATUS               <td>0x0F</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>SPI_CONFIGURE_MASTER                <td>0x10</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>SPI_STATUS                          <td>0x10</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>SPI_MASTER_REQUEST                  <td>0x11</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>SPI_DATA                            <td>0x11</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>SET_PIN_SPI                         <td>0x12</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>SPI_REPORT_TX_STATUS                <td>0x12</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>I2C_CONFIGURE_MASTER                <td>0x13</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>I2C_STATUS                          <td>0x13</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>I2C_WRITE_READ                      <td>0x14</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>I2C_RESULT                          <td>0x14</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>I2C_REPORT_TX_STATUS                <td>0x15</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>ICSP_SIX                            <td>0x16</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>ICSP_REPORT_RX_STATUS               <td>0x16</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>ICSP_REGOUT                         <td>0x17</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>ICSP_RESULT                         <td>0x17</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>ICSP_PROG_ENTER                     <td>0x18</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>ICSP_PROG_EXIT                      <td>0x19</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>ICSP_CONFIG                         <td>0x1A</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>INCAP_CONFIG                        <td>0x1B</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>INCAP_STATUS                        <td>0x1B</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>SET_PIN_INCAP                       <td>0x1C</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>INCAP_REPORT                        <td>0x1C</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
<tr><td>SOFT_CLOSE                          <td>0x1D</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td>tbd</td><td></td><td></td></tr>
</thead>
</table>