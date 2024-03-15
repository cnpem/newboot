CC=arm-none-eabi-gcc
OBJCOPY=arm-none-eabi-objcopy

BOOTLOADER_INC_PATH=inc
BOOTLOADER_SRC_PATH=src
BOOTLOADER_SRCS= \
	$(BOOTLOADER_SRC_PATH)/lpc17_clock.c \
  $(BOOTLOADER_SRC_PATH)/lpc17_iap.c \
  $(BOOTLOADER_SRC_PATH)/lpc17_pincfg.c \
  $(BOOTLOADER_SRC_PATH)/lpc17_progmem.c \
  $(BOOTLOADER_SRC_PATH)/lpc17_uart.c \
  $(BOOTLOADER_SRC_PATH)/main.c \
  $(BOOTLOADER_SRC_PATH)/start_app.c \
  $(BOOTLOADER_SRC_PATH)/startup.s \

LPC17_BOOT_FLAGS= \
	-fno-tree-loop-distribute-patterns \
	-fno-exceptions \
	-fno-unwind-tables \
	-fdata-sections \
	-ffunction-sections \
	-Wall \
	-mcpu=cortex-m3 \
	-mlittle-endian \
	-mthumb \
	-I $(BOOTLOADER_INC_PATH) \
	-mlong-calls


LPC17_LINKER_SCRIPT=../linker/LPC1768_boot.ld
LPC17_BOOT_LINK_FLAGS= \
	$(LPC17_BOOT_FLAGS) \
	-Wl,--gc-sections \
	-nostdlib \
	-nostartfiles \
	-T $(LPC17_LINKER_SCRIPT)

all: newboot.bin

newboot.bin: newboot.elf
	$(OBJCOPY) -O binary $< $@

newboot.elf: $(BOOTLOADER_SRCS)
	$(CC) -o $@ $^ $(LPC17_BOOT_LINK_FLAGS)

clean:
	rm -f newboot.elf newboot.bin
