[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-24ddc0f5d75046c5622901739e7c5dd533143b0c8e959d652212380cedb1ea36.svg)](https://classroom.github.com/a/fbtmGaJp)
# Lab 4 : CEG 3400 Intro to Cyber Security

## Name:

### Task 1: A Shell Game 

Answer the following:

* What port does the provided command open?
* **ANS:** The provided commad open up port 1234.
* What is a Bind Shell and a Reverse Shell (include the links you used in 
  your research!)
* **ANS:** A bind shell allows remote command execution on a target computer over
  the network by enabling an attacker to establish a service on it, to which they
  can connect using the victim's IP address.Bind shell attacks open a gateway in the
  victim's system and wait for the attacker to connect.

  In the reverse shell, the attacker has the listener running on his/her machine and the
  target connects to the attacker with a shell. So that attacker can access the target system.
  Reference:
  https://www.geeksforgeeks.org/difference-between-bind-shell-and-reverse-shell/
* Which type of shell does this command open?
* **ANS:** It will open a bind shell becuase this commad will run in aws which will open the 
  connection/port so that the attacker can connect his system with the aws system and he 
  will also require a ip address which you need for the bind shell. 
* What/whose permissions does this shell provide?
* **ANS:** This shell will provide the root user permissions because by defualt to run sudo command
  you dont need a password in this system.
* Give evidence of your malicious shell running a command:
* **Evidence:**
*  ![original image](/Proof_Lab-4.png)

```
```

---

### Task 2: Iptables

**Reminder Deliverable:** Your iptables file created with `iptables-save`

Please name your file `task2.rules`

* Would this iptables firewall configuration (`task2.rules`) be considered a whitelist or blacklist?  Explain.
* **ANS:** It will be considred blacklist. Blacklist is rules which dont allow certain action in this case
  ports to connect. We are blacklisting port 1234 which means any tacfic coming to 1234 will not be allowed. 
* How did you verify that this worked?  Be verbose!
* **ANS:** I tried this `rm /tmp/f; mkfifo /tmp/f; cat /tmp/f | /bin/sh -i 2>&1 | nc -l 1234 >/tmp/f`
  commad to run in the aws termnal again and then tried to connect again using my other linix terminal using 
  `nc 18.212.247.182 1234` commad but was unable to therefore proviing that this rule wokes. Moreover 
  if i saved this rule in the file name task2.rules which shows that any trafic comming from port 1234 should
  not be accepted.
I
---

### Task 3: Any Port in a Storm

**Reminder Deliverable:** Your iptables file created with `iptables-save`

Please name your file `task3.rules`

Answer the following:

* Would this iptables firewall configuration (`task3.rules`) be considered a whitelist or blacklist?  Explain
* **ANS:** It will be considred whitelist beacue in this list we have allowed the ports which can connect to AWS.
  
* Did you lock yourself out?
  * If no: How did you verify that this worked?
  * **ANS** I tried the same command used in task 1 but chnage the port instead of 1234 i used 8888,4567 and 2 3 other ports 
    but was unable to connect with the terminal which shows the rules that i applied worked and i was still able to ssh beacuse 
    i included that in white list.  
  * If yes: triage, what did you do wrong?  How would you fix it (paste a 
    new attempt at your `task3.rules` right here and try to fix your error)

---

### Extra Credit

Packet.show()

```python

``` 

* What scapy sniff options did you use to JUST show needed packets for this task?

* What are the contents of the packet (what command or response did you capture)?


