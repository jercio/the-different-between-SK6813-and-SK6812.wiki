Welcome to the the-different-between-SK6813-and-SK6812 wiki!
I have a code, it is about sk6812,

like this, 
#ifndef __LEDINPUTDATA_H
#define __LEDINPUTDATA_H

#include "IOSTM8S103F3.h"

#define DATA_HIGH PC_ODR=0xFF          //PC5口定义为数据口
#define DATA_LOW  PC_ODR=0x00
#define _NOP      asm("nop")

void send_24bits(unsigned char data1,unsigned char data2,unsigned char data3);
void reset(void);

#endif


this code I write, But I only control one led, can't control another led, what's problem for it, here have anyone can tell what should I do? 
