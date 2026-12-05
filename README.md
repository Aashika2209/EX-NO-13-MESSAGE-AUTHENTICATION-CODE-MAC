# EX-NO-13-MESSAGE-AUTHENTICATION-CODE-MAC

## AIM:
To implement MESSAGE AUTHENTICATION CODE(MAC)

## ALGORITHM:

1. Message Authentication Code (MAC) is a cryptographic technique used to verify the integrity and authenticity of a message by using a secret key.

2. Initialization:
   - Choose a cryptographic hash function \( H \) (e.g., SHA-256) and a secret key \( K \).
   - The message \( M \) to be authenticated is input along with the secret key \( K \).

3. MAC Generation:
   - Compute the MAC by applying the hash function to the combination of the message \( M \) and the secret key \( K \): 
     \[
     \text{MAC}(M, K) = H(K || M)
     \]
     where \( || \) denotes concatenation of \( K \) and \( M \).

4. Verification:
   - The recipient, who knows the secret key \( K \), computes the MAC using the received message \( M \) and the same hash function.
   - The recipient compares the computed MAC with the received MAC. If they match, the message is authentic and unchanged.

5. Security: The security of the MAC relies on the secret key \( K \) and the strength of the hash function \( H \), ensuring that an attacker cannot forge a valid MAC without knowledge of the key.

## Program:
```

#include <stdio.h>
#include <string.h>

unsigned int generateMAC(char key[], char message[]) {
    unsigned int hash = 5381;
    char data[500];

    strcpy(data, key);
    strcat(data, message);

    for (int i = 0; data[i] != '\0'; i++) {
        hash = ((hash << 5) + hash) + data[i];
    }

    return hash;
}

int main() {
    char key[100], message[300];
    unsigned int mac, receivedMAC, verifyMAC;

    printf("Enter secret key: ");
    scanf("%99s", key);

    printf("Enter message: ");
    scanf(" %299[^\n]", message);

    mac = generateMAC(key, message);

    printf("\nGenerated MAC: %u\n", mac);

    receivedMAC = mac;

    verifyMAC = generateMAC(key, message);

    printf("Received MAC: %u\n", receivedMAC);

    if (verifyMAC == receivedMAC) {
        printf("MAC Verification: SUCCESS\n");
        printf("Message is authentic and unchanged.\n");
    } else {
        printf("MAC Verification: FAILED\n");
        printf("Message has been modified.\n");
    }

    return 0;
}

```


## Output:
<img width="1357" height="777" alt="image" src="https://github.com/user-attachments/assets/f6372d8b-4904-426c-b91d-f3402d3f45b2" />


## Result:
The program is executed successfully.
