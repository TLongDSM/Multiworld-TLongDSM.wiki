# Welcome to the HyronicSB-TLongDSM wiki!

***

# Hướng dẫn cài đặt:

***

# Lưu ý:

**----------------------------------------------------------------------------------------------------------------------**

**Khi bạn dùng file .bat ngoài**

Lỗi như sau:

        [23:15:28 ERROR]: [SimpleProviderStorage] Circular plugin loading detected!
        [23:15:28 ERROR]: [SimpleProviderStorage] Circular load order:
        [23:15:28 ERROR]: [SimpleProviderStorage]   MMOItems -> MythicMobs -> Multiverse-Core -> SuperiorSkyblock2 -> ItemsAdder -> MMOItems
        [23:15:28 ERROR]: [SimpleProviderStorage] Please report this to the plugin authors of the first plugin of each loop or join the PaperMC Discord server for further help.
        [23:15:28 ERROR]: [SimpleProviderStorage] If you would like to still load these plugins, acknowledging that there may be unexpected plugin loading issues, run the server with -Dpaper.useLegacyPluginLoading=true
        [23:15:28 ERROR]: Encountered an unexpected exception
        java.lang.IllegalStateException: Circular plugin loading from plugins MMOItems
                at io.papermc.paper.plugin.storage.SimpleProviderStorage.handleCycle(SimpleProviderStorage.java:78) ~[paper-1.20.1.jar:git-Paper-196]
                at io.papermc.paper.plugin.storage.SimpleProviderStorage.enter(SimpleProviderStorage.java:43) ~[paper-1.20.1.jar:git-Paper-196]
                at io.papermc.paper.plugin.entrypoint.LaunchEntryPointHandler.enter(LaunchEntryPointHandler.java:36) ~[paper-1.20.1.jar:git-Paper-196]
                at org.bukkit.craftbukkit.v1_20_R1.CraftServer.loadPlugins(CraftServer.java:510) ~[paper-1.20.1.jar:git-Paper-196]
                at net.minecraft.server.dedicated.DedicatedServer.initServer(DedicatedServer.java:273) ~[paper-1.20.1.jar:git-Paper-196]
                at net.minecraft.server.MinecraftServer.runServer(MinecraftServer.java:1100) ~[paper-1.20.1.jar:git-Paper-196]
                at net.minecraft.server.MinecraftServer.lambda$spin$0(MinecraftServer.java:317) ~[paper-1.20.1.jar:git-Paper-196]
                at java.lang.Thread.run(Thread.java:858) ~[?:?]
        [23:15:28 ERROR]: This crash report has been saved to: /home/container/./crash-reports/crash-2023-10-25_23.15.28-server.txt

Nguyên nhân do plugin MMOItems tạo thành một vòng lặp khi khởi động.

**Cách khắc phục**

Thêm ```-Dpaper.useLegacyPluginLoading=true``` vào **.bat** trước ```-jar```

vd: 

        -Dpaper.useLegacyPluginLoading=true -jar paper-1.20.1-196.jar -nogui

