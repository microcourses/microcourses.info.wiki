Maybe redo this one with std::string cos I forgot how annoying C was.

```c
#include <stdio.h>
#include <string.h>

void roman(int number, size_t size, char *result) {
    while (number >= 10) {
        number -= 10;
        strlcat(result, "X", size);
    }
    while (number >= 5) {
        number -= 5;
        strlcat(result, "V", size);
    }
}

void check(char *received, char *expected, size_t size) {
    if (strncmp(received, expected, size) == 0) {
        printf(".");
    } else {
        printf("F\nreceived %s, expected %s\n", received, expected);
    }
}

int main(void) {
    char result[1000];
    int inputs[]    = { 1, 2, 3, 4, 5, 10, 11, 14, 20 };
    char *outputs[] = { "I", "II", "III", "IV", "V", "X", "XI", "XIV", "XX", NULL };

    for (int i = 0; outputs[i] != NULL; i++) {
        roman(inputs[i], sizeof(result), result); check(result, outputs[i], sizeof(result));
    }

    return 0;
}
```