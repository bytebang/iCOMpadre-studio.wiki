
## `ic705_set_af_level` Block

![Set AF Level](https://github.com/bytebang/iCOMpadre-studio/assets/11525414/b5241499-a6f5-43b4-8cb5-0b07b8985bf5)

### Overview

This block is used to set the Audio Frequency (AF) level of the radio. 

### Block Usage

The block should be placed in the sequence of blocks where an AF level setting operation is required.

### Block Fields

- **Level**: This field accepts a number input that represents the desired AF level as a percentage (from 0 to 100).

### Input/Output Description

- **Input**: This block accepts a number input which represents the desired AF level. The input should be a number between 0 and 100.
- **Output**: This block does not return a value, but it sends a command to the radio to adjust the AF level.

## `ic705_set_rf_gain` Block

![Set RF gain](https://github.com/bytebang/iCOMpadre-studio/assets/11525414/596ed756-3c0d-42d6-945d-59c1b57d39cd)

### Overview

This block is used to set the RF gain level of the radio.

### Block Usage

The block should be placed in the sequence of blocks where an RF gain level setting operation is required.

### Block Fields

- **Gain**: This field accepts a number input that represents the desired RF gain level as a percentage (from 0 to 100).

### Input/Output Description

- **Input**: This block accepts a number input which represents the desired RF gain level. The input should be a number between 0 and 100.
- **Output**: This block does not return a value, but it sends a command to the radio to adjust the RF gain level.


## `ic705_set_squelch_level` Block

![Set Squelch Level](https://github.com/bytebang/iCOMpadre-studio/assets/11525414/daf4490c-2364-4ccf-ac66-dd2e2cecd3bb)

### Overview

This block is used to set the squelch level of the radio.

### Block Usage

The block should be placed in the sequence of blocks where a squelch level setting operation is required.

### Block Fields

- **Level**: This field accepts a number input that represents the desired squelch level as a percentage (from 0 to 100).

### Input/Output Description

- **Input**: This block accepts a number input which represents the desired squelch level. The input should be a number between 0 and 100.
- **Output**: This block does not return a value, but it sends a command to the radio to adjust the squelch level.


## `ic705_getfrequency` Block

![Get frequency](https://github.com/bytebang/iCOMpadre-studio/assets/11525414/97edec65-ab9f-4243-b899-be24edbca2a5)


### Overview

This block is used to get the current frequency of the radio. You can choose between different units of the frequency.

### Block Usage

The block should be placed in the sequence of blocks where a frequency reading operation is required.

### Block Fields

- **Unit**: This field allows you to select the unit of frequency. Options include Hz, kHz, and MHz.

### Input/Output Description

- **Input**: This block does not accept an input.
- **Output**: This block returns a number representing the current frequency of the radio in the selected unit.


## `ic705_get_af_level` Block

![image](https://github.com/bytebang/iCOMpadre-studio/assets/11525414/cb2fafa9-dcef-4583-ac34-750b7cc506cc)

### Overview

This block is used to get the current Audio Frequency (AF) level of the radio.

### Block Usage

The block should be placed in the sequence of blocks where an AF level reading operation is required.

### Block Fields

- None.

### Input/Output Description

- **Input**: This block does not accept an input.
- **Output**: This block returns a number representing the current AF level of the radio in percentage.


## `ic705_get_rf_gain` Block

![Get RF gain](https://github.com/bytebang/iCOMpadre-studio/assets/11525414/48388519-b5f2-4d99-8723-65a05b455cdb)

### Overview

This block is used to get the current RF gain level of the radio.

### Block Usage

The block should be placed in the sequence of blocks where an RF gain level reading operation is required.

### Block Fields

- None.

### Input/Output Description

- **Input**: This block does not accept an input.
- **Output**: This block returns a number representing the current RF gain level of the radio in percentage.


## `ic705_get_squelch_level` Block

![Get squelch level](https://github.com/bytebang/iCOMpadre-studio/assets/11525414/96e96324-81af-40f4-8146-fcbd364415f5)

### Overview

This block is used to get the current squelch level of the radio.

### Block Usage

The block should be placed in the sequence of blocks where a squelch level reading operation is required.

### Block Fields

- None.

### Input/Output Description

- **Input**: This block does not accept an input.
- **Output**: This block returns a number representing the current squelch level of the radio in percentage.