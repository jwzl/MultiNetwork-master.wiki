# 1. Android Networking 

            Android network API
Control/Monitor	API|Data communication API
-------------------|----------------------
ConnectivityManager<br/>ConnectivityService<br/>NetworkFactory<br/>Netd<br/>Linux Network API|Java Socket / Android Jni socket/ packaged<br/> API based on socket(such as http/ssl and so on.) <br/>Linux Socket



**Control/Monitor API:** <br/>
Like the control bus of a device. The primary responsibilities of these API:
   1) Monitor network connections (Wi-Fi, mobile, Ethernet etc.)
   2) Send broadcast intents when network connectivity changes
   3) Attempt to "fail over" to another network when connectivity to a network is lost
   4) Provide an API that allows applications to query the coarse-grained or fine-grained state of the available networks
   5) Provide an API that allows applications to request and select networks for their data traffic
   6) start/stop the assigned network, etc.

**Data communication API:** 

Like the data bus of a device. The primary responsibilities of these API:
   1) Provide some API for an application to communicate with other peer in this network. 


# 2. Android Multi-networking App.

Before show the APP, we introduce some Multi-networking API for you.	


   **1) Binds the current process to network:**


`boolean bindProcessToNetwork (Network network)`

Detailed description please refer to: [here]( https://developer.android.com/reference/android/net/ConnectivityManager.html#bindProcessToNetwork(android.net.Network))

To assign a network interface by force, you should use this api.

   **2) Build network request:**

``void registerNetworkCallback (NetworkRequest request,``
              ``ConnectivityManager.NetworkCallback networkCallback)``

Detailed description please refer to: [here](https://developer.android.com/reference/android/net/ConnectivityManager.html#registerNetworkCallback(android.net.NetworkRequest,%20android.net.ConnectivityManager.NetworkCallback))
		
And a demo for this api's application:
		
   `` NetworkRequest.Builder builder;``  <br/>
   ``builder = new  NetworkRequest.Builder();``  <br/>
   ``// Clear all capability.``  <br/>
   ``builder.removeCapability(NetworkCapabilities.NET_CAPABILITY_NOT_VPN);``  <br/>
   ``builder.removeCapability(NetworkCapabilities.NET_CAPABILITY_NOT_RESTRICTED);``  <br/>
   ``builder.removeCapability(NetworkCapabilities.NET_CAPABILITY_TRUSTED);`` <br/>
    
   ``builder.addTransportType(NetworkCapabilities.TRANSPORT_CELLULAR);`` <br/>
   ``CMgr.registerNetworkCallback(builder.build(), new ConnectivityManager.NetworkCallback(){`` <br/>
        ``@Override``  <br/>
        ``public void onAvailable(Network network) {`` <br/>
	   ``// this network is on available``  <br/>
	   ``...........``  <br/>
        ``}``   <br/>
         ``@Override``  <br/>
        ``public void  onLost(Network network) {`` <br/>
            ``// this network is on lost``  <br/>
               ``......`` <br/>
        ``}``  <br/>
   ``});`` <br/>

These two API are the key point to finished Android M Multi-networking App.						

About the android Multi-networking App demo, please refer to [here](https://github.com/jwzl/MultiNetwork-master/tree/master/Android_Demo/NetClient).

In theory, since android M support Multi-networking, this should be all steps for Multi-networking.

But in reality, there are stil some bug to be fixed by modifying the source code of framework. 


# 3. Android M network's mechanism of connectivity & mangement

To study the Android Multi-networking's mechanism of connectivity & mangement, there are
two important Objects to be clear: **Networkrequest** and **NetworkAgent**.


## 3.1 Networkrequest

As the name described, it's a request for one or more network type. For example, you need 
a network of ethernet type, you should build a networkrequest for ethernet. And if you need
a network of all type (ethernet, wifi, mobile), you should build a networkrequest for all network
type.	


## 3.2 NetworkAgent

As the name described, it's a agent of a network. This network is controled or monitored by
this networkAgent, that is ,  the networkAgent is stand for the network in a sense.  The NetworkAgent
is created by Networkfactory. For a network type, it just has only one networkfactroy, and for a networkfactory, it can have many networkAgent. The networkAgent is just only for one networktype. 
For example, the networkfactory is like a water Supplement factory, and the networkAgent is like a water tap in your house. Once you need the water, you just open the water tap to get water instead of going to the water Supplement factory.

Network interface is started/stopped indirectly by the NetworkAgent (directly by NetworkFactory). 
