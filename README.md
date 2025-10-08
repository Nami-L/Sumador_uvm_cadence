# Sumador_uvm_cadence
Configuracion de Makefile para simular y compilar en UVM usando CADENCE


![Esquema del sumador](prueba.png)


The UVM architecture consists of many modules, where each module has a specific task.
The following figure shows how this architecture is connected using the UVM hierarchy:
- Top
  - Test
    - Environment
      - Agent 
        - Monitor
        - Driver
        - Sequencer
- DUT    

![Jerarquí del ambien de verificación UVM](testuvm2.png)


Este proyecto tiene como objetivo que el usuario entienda como se construye una arquitectura UVM Básica.


## Setup

A continuación se colocan una serie de comando que deben ejecutarse desde terminal.

```bash
# Definir variables de entorno
setenv GIT_ROOT `git rev-parse --show-toplevel`
setenv UVM_WORK $GIT_ROOT/work/uvm
setenv UVM_ROOT $GIT_ROOT/verification/uvm

# Crear directorio y entrar en él
mkdir -p work/uvm
cd work/uvm

# Crear enlaces simbólicos
ln -sf $GIT_ROOT/verification/uvm/scripts/makefiles/Makefile.xrun Makefile
ln -sf $GIT_ROOT/verification/uvm/scripts/setup/setup_cadence_eda.sh

# Fuente del script de configuración (csh/tcsh)
# Es solo para declarar la variable  UVM_ROOT definida para los archivos .
# Escribir bash en terminal
source setup_synopsys_eda.tcsh

# Ejecutar make
make
