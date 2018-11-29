We have 3 parts in this project:
1. Effect of Window Size
   * The client program has a command line argument (2nd last) for window size. We run the program 5 times for each window size (1,2,4,8,16,..1024) and calculate the average time delay for each window.
Client args: MSS = 500, window = (1..1024)
Server args: p = 0.05
2. Effect of MSS
   * The client program has a command line argument (last) for MSS. We run the program 5 times for each MSS (100, 200, ..., 1000) and calculate the average time delay for each MSS.
Client args: MSS = (100..1000), window = 64
Server args: p = 0.05
3. Effect of loss probability p
   * The server program has a command line argument (last) for probability. We run the program 5 times for each probability (0.01, 0.02, ..., 0.10) and calculate the average time delay for each probability.
Client args: MSS = 500, window = 64
Server args: p = (0.01..0.1)