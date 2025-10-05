# data-structures-project-1
#include <stdio.h>
#include <string.h>

#define MAX 100

typedef struct {
    int top;
    char data[MAX];
} Stack;

void push(Stack *s, char c) {
    s->data[++(s->top)] = c;
}

char pop(Stack *s) {
    return s->data[(s->top)--];
}

int isPalindrome(char str[]) {
    Stack s;
    s.top = -1;
    int i, len = strlen(str);

    
    for (i = 0; i < len; i++) {
        push(&s, str[i]);
    }
    for (i = 0; i < len; i++) {
        if (str[i] != pop(&s)) {
            return 0; 
        }
    }

    return 1; 
}

int main() {
    char str[MAX];
    printf("Enter a string: ");
    fgets(str, sizeof(str), stdin);
    str[strcspn(str, "\n")] = 0; 

    if (isPalindrome(str)) {
        printf("%s is a palindrome.\n", str);
    } else {
        printf("%s is not a palindrome.\n", str);
    }

    return 0;
}
