### Validation

The validation process was carried out by both the developer, me, and the customer. We will be using integration methods to check if the system works, this will be checking if all of the parts of the program work together successfully, and this will be completed during the beta stage.

| **Name** | **Input** | **Expected output** | **Actual output** | **Pass/Fail** |
| --- | --- | --- | --- | --- |
| Developer\_encrypt\_1 | Test input | T uetiptsn  | T uetiptsn  | Pass |
| Client\_encrypt\_1 | Test | Whiw | Whiw | Pass |
| Developer\_decrypt\_2 | T uetiptsn | Test input | Test input | Pass |
| Client\_decrypt\_2 | Whiw | Test | Test | Pass |

### Performance

The customer then tested the performance of the program by timing the amount of time it takes to encrypt and decrypt a message. Each test will pass if the customer with the amount of time it took. A long string will be entered to see how long it will take, this should give the maximum time it will take.

| **Name** | **Input** | **Expected output** | **Actual output** | **Pass/Fail** |
| --- | --- | --- | --- | --- |
| Encrypt\_speed\_test\_1 | abcdefghijklmnopqrstuvwxyz | defghijklmnopqrstuvwxyzabc in less than 1 second | defghijklmnopqrstuvwxyzabc in less than 1 second | Pass |
| Decrypt\_speed\_test\_2 | defghijklmnopqrstuvwxyzabc | abcdefghijklmnopqrstuvwxyz in less than 1 second | abcdefghijklmnopqrstuvwxyz in less than 1 second | Pass |



### User acceptance

After the client tested all of the features that they wanted to, I provided them with a series of questions that will show me, the developer, how happy they are with the product and what changes that are needed.

The questions that are needed to be answered are:

1. Are the encryption methods to the standard that you have set?
2. Are the messages encrypted fast enough?
3. What do you think of the user interface?
4. Do all of the encryption methods work?
5. Is the program easy to use?

Below are the client&#39;s answers:

1. The encryption methods match the requirements that I have set and they hide the messages well
2. The messages are encrypted almost instantly, so yes
3. The user interface is aesthetically pleasing and it&#39;s easy to understand how to use the program
4. I can confirm that all encryption and decryption methods work

The program is very easy to use and we will have no trouble with trying to use it