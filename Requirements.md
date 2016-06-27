## Problem
A machine on the network is consuming all the Internet bandwidth, causing other machines to be unable to access the Internet reliably.

## Aim
Determine which machine is consuming all the bandwidth and limit/kick them.

We will do this by collecting network statistics

## View the following statistics
- Realtime view of who is using bandwidth
- `local | remote | down | up`
- View top local down and up
- Select local
 - `remote | down | up`
 - View total down, up for local
 - View list of remotes for that local and their down, up
 - Sort based on down, up
- Select Remote
 - View total down, up for remote
 - View list of locals that connected to that remote
 - View their down, up
- View stats by minute, hour, day, week, month
- View total down, up for that period
- To view stats for a smaller period, say 5 minutes. 
 Then the total summary of those 5 minutes are combined and displayed

## Requirements (PENDING REVIEW)
- Collect the following statistics
    - **Data transfered** for each Client
    - Current **bandwidth** being used by each client
    - **Client <-> Host** Connections
        - Essentially **browsing history**
        - Bob connected to youtube.com
        - Jane connected to dropbox.com
        - John connected to 124.56.4.88
        - Joe connected to pornhub.com
- **Limit client** once their data transfer **quota has been reached**
    - Bob can only tranfer 10 GiB per month. After that we slow him down.
- Fairly **distribute the bandwidth** (QoS?)
    - If only Bob is using the network, give him everything
    - If Jane starts downloading, allocate her sufficient bandwidth
    - **Prioritize** certain connections
        - Gaming
        - Web surfing
- ~~**Block** certain **host domains** and IP addresses~~
    - If each client gets its own data quota, I guess they can do with it as they wish.
- **Limit** bandwidth to certain hosts
    - An unknown client is trying to access porngrub.net, Limit their speed
- **Link IP/MAC** addresses with a **certain user**
    - MAC/IP x and y belongs to Bob. Count traffic from x and y under his account
- **Display statistics** to registered users
    - Make it possible to Jane can see how much data she has left
- Collect and display **MAC Addresses** for further identification


### Client <-> Host Data Transfered

| Source | Destination | Data Transfered |
| ------ | ----------- | --------------- |
| 192.168.1.103 | Dropbox.com | 104 MiB
| Dropbox.com   | 192.168.103 | 1.87 GiB

Which becomes:

| Client | Host | Download | upload |
| ------ | ---- | -------- | ------ |
| 192.168.1.103 | Dropbox.com | 104 MiB | 1.87 GiB

Also display client MAC address.
