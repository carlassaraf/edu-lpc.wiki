## Guía

El propósito de este documento es proporcionar una guiá de como usar el repositorio de _EDU LPC_ en un proyecto con un microcontrolador de la familia de LPC. Se va a tratar:

- Configuración de MCUXpresso para trabajar con EDU LPC.
- Uso de las bibliotecas proporcionadas.
- Uso de la interfaz.


### Configuración de MCUXpresso

Para poder trabajar con EDU LPC, se necesita crear un proyecto nuevo en MCUXpresso en `C/C++` usando el SDK para LPC que brinda NXP. Los siguientes drivers **tienen** que formar parte del proyecto para no tener inconvenientes al importar las bibliotecas:

- _fsl_adc_
- _fsl_clock_
- _fsl_common_
- _fsl_ctimer_
- _fsl_dac_
- _fsl_gpio_
- _fsl_i2c_
- _fsl_iocon_
- _fsl_pint_
- _fsl_power_
- _fsl_reset_
- _fsl_sctimer_
- _fsl_swm_
- _fsl_swm_connecions_
- _fsl_syscon_
- _fsl_syscon_connections_
- _fsl_usart_

A la fecha actual, EDU LPC no hace uso de:

- _fsl_spi_
- _fsl_capt_
- _fsl_dma_
- _fsl_iap_


### Bibliotecas

Estas se encuentran en el repositorio bajo el directorio [libs](https://github.com/carlassaraf/edu-lpc/tree/master/libs). Estas deben incluirse en el directorio `source` del proyecto que se haya creado. Una vez hecho eso, solo queda incluir en nuestro programa principal lo siguiente:

```cpp
/* EDU LPC include file */
#include "EDU_LPC.h"
/* User include files */


/* Main program */
int main(void) {
    /* EDU LPC object initialization */
	EDU_LPC lpc;
    /* Other user variables */

    /* Forever loop */
    while(1) {
        /* Communication handler */
    	lpc.handler();
        /* User code */

    }
    /* End program */
    return 0;
}

```

El `include` se asegura de incluir todas las bibliotecas asociadas y, especialmente, la clase `EDU_LPC`.

La llamada al contructor del `EDU_LPC` crea una instancia de la clase e inicializa los periféricos asociados. 

Luego, la llamada al método `handler()` se encarga de interpretar y ejecutar lo que llegue por parte de la interfaz.