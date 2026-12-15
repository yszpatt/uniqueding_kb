# SPDX-License-Identifier: MIT

if(CONFIG_ZMK_INPUT_PROCESSOR_ACCELERATION)
  target_sources(app PRIVATE src/input_processor_accel.c)
endif()
