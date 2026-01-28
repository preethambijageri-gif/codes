--------------------------------------------------------------------------------------------------------------------------------
1) Panel Installation and Wings command :
   bash <(curl -s https://pterodactyl-installer.se/)
--------------------------------------------------------------------------------------------------------------------------------
2) Swap memory commands :
   fallocate -l 8G /swapfile                         ------------> 1️⃣ Create swap file
   chmod 600 /swapfile                               ------------> 2️⃣ Secure the swap file
   mkswap /swapfile                                  ------------> 3️⃣ Format it as swap
   swapon /swapfile                                  ------------> 4️⃣ Enable swap
   swapon --show                                     ------------> 5️⃣ Verify it’s active
   free -h                                           ------------> (You should now see Swap: 8G)
   echo '/swapfile none swap sw 0 0' >> /etc/fstab   ------------> 6️⃣ Make it permanent (VERY IMPORTANT)
   sysctl vm.swappiness=10                           ------------> This prevents aggressive swapping:
   echo 'vm.swappiness=10' >> /etc/sysctl.conf       ------------> Persist it
   
