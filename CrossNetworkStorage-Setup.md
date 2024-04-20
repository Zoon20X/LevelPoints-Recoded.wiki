# What is it?
Alot of people want to store playerdata network wide, so to make it easier i built a custom system that works better then SQL for this type of storing
# Why not use SQL?
So the main reason why SQL doesn't work for this type of plugin is due to the demanding performance of sql since the data in the plugin needs to be constantly updated, sql isn't designed for that type of system. CNS works by updating data directly to the proxy and than the server the player is attempting to join pulls that data only when it is updated, the whole system runs on the network and not on third party servers

# How to use
CNS is pretty easy to setup, even easier if all servers including the proxy are hosted on the same machine

## Same Machine
