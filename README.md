# QN2 - Exceptions

This covers exceptions, finally, and try-with-resources.

## Files

- ExceptionTrace.java - has the mystery() and risky() methods from the question, with a main that runs and prints both
- InsufficientFundsException.java - custom checked exception
- PaymentAccount.java - has withdraw() that throws InsufficientFundsException
- FileReadSafe.java - the file reading snippet rewritten with try-with-resources so it can't leak the handle

## a) mystery()

Prints A then C, and the caller prints 3.

The try block prints A and does return 1, but before it actually returns anything the finally block has to run first since finally always runs. The finally block prints C and then does return 3, and since finally also has a return in it, that one wins and overrides the 1 completely. The catch never runs because nothing was thrown.

## b) risky(0) and risky(2)

risky(0) prints caught then done, and returns -1.
x is 0 so it throws inside the try, catch runs and prints caught and stages -1 to return, then finally prints done but has no return of its own so -1 stays.

risky(2) prints done, and returns 5.
try computes 10/2 = 5 with no exception, no print inside try itself, then finally runs and prints done, again no return there so 5 stays.

The difference between the two methods is mystery()'s finally has its own return which hijacks everything, risky()'s finally is just a print so whatever was returned before it stays.

## c) checked exception

InsufficientFundsException extends Exception (not RuntimeException) so it's checked, meaning withdraw() has to declare it with throws and anyone calling withdraw() has to either catch it or declare it too, the compiler forces this.

Checked exceptions are for things you can reasonably expect to happen and should recover from, like a file missing or not enough balance. Unchecked ones (extend RuntimeException) are usually bugs like NullPointerException, the compiler doesn't force you to handle those.

## d) try-with-resources

Original code closes br as the very last line, so if readLine() throws, close() never runs and the file stays open. Putting the BufferedReader inside try(...) instead makes Java close it automatically no matter how the block exits, so there's no leak possible.

## Run

```
cd src
javac *.java
java ExceptionTrace
java PaymentAccount
java FileReadSafe
```

Rodrick Bonganwa
Bachelor of Software Engineering, Victoria University
