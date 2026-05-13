DS1:
STEP 1 — Compile Programs
         javac *.java
STEP 2 — Start RMI Registry
         rmiregistry
STEP 3 — Run Server
         java AddServer
STEP 4 — Run Client
        java AddClient localhost 10 20
   or   java AddClient 127.0.0.1 5 40

   DS2:
   Make Calculator.idl file and CaalculatorImpl.java
1)In cmd put -> 
  idlj -fall Calculator.idl
2)Compile all java files -> 
  javac *.java CalculatorApp/*.java
3)Open three cmd -> tnameserv -ORBInitialPort 1050
                  java Server -ORBInitialPort 1050 -ORBInitialHost localhost
                  java Client -ORBInitialPort 1050 -ORBInitialHost localhost

DS3:
Compile -> gcc -fopenmp sum.c
Run as -> ./a.out
optional -> set OMP_NUM_THREADS=4
            sum

DS4:
1)Compile java file
  javac Server.java
  javac Client.java
2)Run Server
  java Server
3)Run Client in three different terminals
  java Client

DS5:
1)Compile
  javac Process.java
2)Run Processes Open 3 terminals ->
  java Process 1 5001 5002
  java Process 2 5002 5003
  java Process 3 5003 5001

BULLY:
1)Compile
  javac Process.java
2)Run Processes Open 3 terminals ->
  java Process 1 5001 5002
  java Process 2 5002 5003
  java Process 3 5003 5001

RING:
1)Compile
  javac RingProcess.java
2)Run Processes
  java RingProcess 1 6001 6002
  java RingProcess 2 6002 6003
  java RingProcess 3 6003 6001

DS7:
1)Compile
  javac Server.java
  javac Client.java

2) Run server 
  java Server

3) New terminal Run Client
  java Client


also check on browser -> http://localhost:8000/add?a=20&b=30
