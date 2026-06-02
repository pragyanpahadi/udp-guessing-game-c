How to run:

1) Compile the code:

    - Open terminal, navigate to guess_game and enter: 
        gcc server.c -o server  &
        gcc client.c -o client
    Two executables server and client will be made after compilation

2) Run the code:

    -Open two seperate terminals for client and server side, navigate to guess_game in both terminals

    -On one terminal, enter:
        ./server
    This will run the server side executable that we just compiled

    -On other terminal, enter:
        ./client
    This will run the client side executable that we just compiled

3) Now we can guess the number generated on server side on client side, Hints like Too low, Too low or Correct
   will be given to the user.