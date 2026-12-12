CROSS_COMPILE ?= aarch64-linux-gnu-

CC = $(CROSS_COMPILE)gcc

CFLAGS = -Wall -Wextra -fPIC
LDFLAGS = -Wl,-rpath,'$$ORIGIN'

all: libmessage.so hello

message.o: message.c message.h
	$(CC) $(CFLAGS) -c message.c -o message.o

main.o: main.c message.h
	$(CC) $(CFLAGS) -c main.c -o main.o

libmessage.so: message.o
	$(CC) -shared -o libmessage.so message.o

hello: main.o libmessage.so
	$(CC) main.o -L. -lmessage $(LDFLAGS) -o hello

clean:
	rm -f *.o hello libmessage.so

.PHONY: all clean

