# A brief explanation of how we networked with the wearable (raspberry pi)

Originally we had intended to use bluetooth and real time communication, before discovering this wouldn't be feasible through even a small amount of water. So we turned to an alternative, sending a file with workout information to the wearable device to require minimal communication.

This immediately ran into a roadblock that is responsible for the strange behavior you may notice in WorkoutCreationActivity.java and SwimActivity.java, namely that on the Texas A&M network we cannot set the raspberry pis to use static IP addresses. The "IPFetcherTask" subclass within WorkoutCreationActivity.java shows our solution.

1. First the Raspberry Pis were equipped with scripts activating on a schedule to upload a text file containing their own ip address to one of our teammate's personal server.
2. The Application opens an input stream directed at _one_ of these text files (the one on board the pi in the device) to store this address
3. The application then makes use of this ip address and JSCH to use SFTP to send a json file containing information to the device.
4. When retreiving information the same process is used except the json is transferred from the device to the application.

If you intend to use this method (we do not necessarily recommend it) you will need to create the script to upload the ip.txt file and a server to store it accessibly. I recommend however that you find an alternative solution to transfer the file or data to and from the device.