In this tutorial, we will improve upon the timestep project by making everything run on a single step. You may have noticed that the timestep has a pattern like this:

However, this in a physical sense means that the data from socket takes a whole timestep to arrive at processor and control, then another timestep for the processor data based on that socket data to reach control. For a real-time system such as a smart grid, it will be no longer relevant by the time the socket gets the data back several timesteps later. Thus, we want it to do everything in just one timestep like this:

A working example code can be found in the tutorials folder as timesync demo

### The procedure:
1. Open the WebGME from timestep and click on one of the C2WInteractionRoot objects you want to have occur without a time delay.
2. Under Property Editor -> Order, change "timestamp" to "receive"
3. Repeat for all other C2WInteractionRoot objects you want to have occur without a time delay. In this demo, these are sockToProc, sockToCtrl, procToCtrl. Do NOT change ctrlToSock.
4. In Eclipse or other Java editor, make the following changes:
* In control.java, processor.java, and socket.java, at the top, add the import line:
`import org.cpswt.utils.CpswtUtils;`
* Socket does not receive an interaction without time delay, but it sends two. In socket.java, on the lines that tell the socket to send data, remove the part ", currentTime + getLookAhead()"
For example,
Before: `vsockToProc.sendInteraction(getLRC(), currentTime + getLookAhead());`
After:  `vsockToProc.sendInteraction(getLRC());`
* Control only receives interactions without time delay. In control.java, where variables are declared, create two booleans and set them to false. I suggest names `recProc `and `recSock`. Declare with: `private boolean variableName = false;`
* We need to set these variables to true when the interaction is received. Find the `handleInteractionClass `methods (there are two). After the log.info line in one of them, set one of the booleans to true using the line `variableName = true;`. Repeat for the other `handleInteractionClass ` using the other boolean.
* Next, we add a while loop that tells it to wait before sending new data until both variables are true, so it received the interactions. Immediately above the big block of commented code that says "Set the interaction's parameters," add the following:
   `while (!receivedSimTime || !recProc) {`
      `log.info("waiting to receive SimTime...");`
      `synchronized (lrc) {`
             `lrc.tick();`
      `}`
      `checkReceivedSubscriptions();`
      `if (!receivedSimTime || !recProc) {`
             `CpswtUtils.sleep(1000);`
      `}`
  `}`
* If the two booleans are not reset to false again, on the next timestep it still will read true and will not get reset. To fix this, set each variable to false right after the while loop with:
   `receivedSimTime = false;`
   `recProc = false;`