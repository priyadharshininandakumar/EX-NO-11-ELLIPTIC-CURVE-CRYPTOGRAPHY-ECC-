# EX-NO-11-ELLIPTIC-CURVE-CRYPTOGRAPHY-ECC

## Aim:
To Implement ELLIPTIC CURVE CRYPTOGRAPHY(ECC)


## ALGORITHM:

1. Elliptic Curve Cryptography (ECC) is a public-key cryptography technique based on the algebraic structure of elliptic curves over finite fields.

2. Initialization:
   - Select an elliptic curve equation \( y^2 = x^3 + ax + b \) with parameters \( a \) and \( b \), along with a large prime \( p \) (defining the finite field).
   - Choose a base point \( G \) on the curve, which will be used for generating public keys.

3. Key Generation:
   - Each party selects a private key \( d \) (a random integer).
   - Calculate the public key as \( Q = d \times G \) (using elliptic curve point multiplication).

4. Encryption and Decryption:
   - Encryption: The sender uses the recipient’s public key and the base point \( G \) to encode the message.
   - Decryption: The recipient uses their private key to decode the message and retrieve the original plaintext.

5. Security: ECC’s security relies on the Elliptic Curve Discrete Logarithm Problem (ECDLP), making it highly secure with shorter key lengths compared to traditional methods like RSA.

## Program:
```

#include <stdio.h>

int main()
{
    int p, a, b, x, y, d;
    int i, m, inv, lambda, nx, ny;

    printf("Enter prime number: ");
    scanf("%d", &p);

    printf("Enter a and b: ");
    scanf("%d %d", &a, &b);

    printf("Enter base point (x, y): ");
    scanf("%d %d", &x, &y);

    printf("Enter private key: ");
    scanf("%d", &d);

    int gx = x, gy = y;

    for (i = 1; i < d; i++)
    {
        m = (3 * x * x + a) % p;

        inv = 1;
        while ((m * inv) % p != 1)
            inv++;

        lambda = (m * inv) % p;

        nx = (lambda * lambda - 2 * x) % p;
        ny = (lambda * (x - nx) - y) % p;

        if (nx < 0) nx += p;
        if (ny < 0) ny += p;

        x = nx;
        y = ny;
    }

    printf("\nElliptic Curve Cryptography\n");
    printf("Base Point G = (%d, %d)\n", gx, gy);
    printf("Private Key = %d\n", d);
    printf("Public Key Q = (%d, %d)\n", x, y);

    return 0;
}
```
## Output:
<img width="892" height="593" alt="image" src="https://github.com/user-attachments/assets/815170ef-7e5a-4fca-bea1-1738161a5715" />

## Result:
The program is executed successfully

