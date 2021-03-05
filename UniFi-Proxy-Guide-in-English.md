## Contents
* Overview
* System requirements
* Installation and Setup
* Command line options and runtime control
* The configuration file
* Script using
* Integration to monitoring system
   - Zabbix

## Overview
UniFi Proxy - is a TCP server written in Perl and based on the UniFi Miner code, which helps delivery to the monitoring system (Zabbix or other, that used shell's utility to taken data - like Cacti) operational data - metrics and settings obtained from the UniFi controller via API, provided by Ubiquiti. Zabbix Low-level Discovery (LLD) protocol are supported.

The time spended to request, measured on a small 6th access points installation, listed in the following table:

| Miner 1.0.0 (w/o PPerl) | Miner 1.0.0 (PPerl) | Proxy (netcat) | Proxy (unifi_proxy_get) | Proxy (unifi.so) |
|-------------------------|---------------------|----------------|-------------------------|------------------|
| ~0m0.056s               | ~0m0.023s           | ~0m0.005s      |  ~0m0.003s              |  ~0m0.006s       |

**Note**: All runs, except for the _unifi.so_ configuration, performed from the command line. 
The run time of the _unifi.so_ module include start & runtime overhead of _zabbix_agentd / zabbix_get_ utilities. In case with module, that already loaded in memory, this time will be much less - specially testing utility reach the speed ~1,000 requests per second. Request parameters: _-a sum -s default -o uap -k vap\_table.[is\_guest=1].is\_guest_ for Miner and _sum,uap,default,vap\_table.[is\_guest=1].is\_guest_ for Proxy.

Through UniFi Proxy and UniFi Miner conceptual proximity, this guide will consider the Proxy's specific questions only. Answers to most questions can be found in the [UniFi Miner guide](https://github.com/zbx-sadman/unifi_miner/wiki/UniFi-Miner-guide-in-English). Also, UniFi Miner recommended to testing the connection to the UniFi controller, test and debug queries before using them in UniFi Proxy.

The practical result of cooperation UniFi Proxy and Zabbix is a graph like shown below.

The number of clients served by the access points (UAP)

![Zabbix: connected clients](https://user-images.githubusercontent.com/12827470/110085257-f2b3ac00-7da1-11eb-9e31-b772015dbbf7.png)

Wireless network traffic

![Zabbix: wireless traffic](https://user-images.githubusercontent.com/12827470/110085376-14ad2e80-7da2-11eb-8065-7b40d521822d.png)

The number of wireless access points within the site on a particular condition

![Zabbix: UAPs number](http://community.ubnt.com/t5/image/serverpage/image-id/53221i96063A4C5769E904/image-size/original)

## System requirements

1. Linux OS; 
2. UniFi controller v2, v3, v4, v5. 

## Installation and Setup
UniFi Proxy installation is a bit more complicated than Miner:

1. Get the software from the GitHub: `git clone https://github.com/zbx-sadman/unifi_proxy`;
2. Install necessary Perl modules. You can use Perl tools - `cpan JSON JSON::XS IO::Socket::SSL IO::Socket::IP LWP LWP::Protocol::https Data::Dumper Time::HiRes` or the package manager of your operating system - `aptitude install libjson-perl libjson-xs-perl libwww-perl liblwp-protocol-https-perl libio-socket-ssl-perl libio-socket-ip-perl libdata-dumper-simple-perl libtime-hires-perl`;
3. Make Perl-script executable: `chmod 0755 usr/local/sbin/unifi_proxy.pl`

UniFi Proxy ready for work, but you must create or edit the configuration file _etc/unifi_proxy/unifi_proxy.conf_ if using the parameters with non-default values is assumed. This file can be placed in any convenient location, with point this location in **-C** command line options or into the CONFIG_FILE_DEFAULT variable inside Perl-script. Configuration file's directives will be described in the "Configuration file" section of this Guide.

Note that since version 1.3.4 you can specify which JSON backend should be used: [https://metacpan.org/pod/JSON#CHOOSING-BACKEND](https://metacpan.org/pod/JSON#CHOOSING-BACKEND). Also, the module IO::Socket::IP, applied in the same version supports the IPv6 protocol.

## Command line options and runtime control
Unlike UniFi Miner, Proxy have a few command-line options:

     unifi_proxy.pl [-D] [-C /path/to/config/file]

where:

##### -D 
Background run (daemon mode) switch.

Using of this option entail deattaching UniFi Proxy process from the console. Otherwise Perl-script will run as usual console program, print debug messages and can be interrupted by _^C_,

##### -C [ _/etc/unifi_proxy/unifi_proxy.conf_ ]
The path to the configuration file.

In addition to command-line options UniFi Proxy system reacts to the TERM signal with stop execution.

Alarm sending can be done with _killall_ utility: `killall -s <SIGNAL> unifi_proxy.pl`

## The configuration file
If you already have used Zabbix, the UniFi Proxy configuration file format will seem very familiar. However, not to be confused Zabbix directives with Proxy directives.
So, through UniFi Miner gave its program code to Proxy, the majority of Proxy directives mean the same that Miner's command line options and you can refer to its manual for detailed explanations.

##### MaxClients [ _10_ ]
The maximum number of concurrent TCP connections to the UniFi Proxy server.

The directive is similar to the same parameter of the Apache HTTP-server.

##### ListenPort [ _8448_ ]
The port number to accept incoming connections

##### ListenIP [ _127.0.0.1_ ]
The IP address to listen for incoming connections. Work in IPv6 networks has not been tested, but the IO::Socket::IP Perl module supports this protocol.

##### StartServers [ _3_ ]
Number of preforked server instances, which accept and process user requests.

This option allows you to speed up the work by parallelizing processes. Similar directive to Apache HTTP-server _StartServers_.

Too big value leads to an increased RAM consumption.

##### MaxRequestsPerChild [ _1024_ ]
Number of request (open-process-close sessions are consider only), served before preforked server reborn.

This feature allows you to avoid problems with memory leaks due to errors in internal processes. Also, directive similar to the Apache HTTP-server's directive.

Too small value will leads frequent restart of server processes that will increase the load on the system.

##### CacheDir [ _/dev/shm_ ]
The location of the cache files store.

To achieve maximum efficiency in the use of the cache, I recommend use RAM-disk as cache store.

##### CacheMaxAge [ _60_ ]
The maximum "age" of cache files in seconds.

When exceeding this age detected - the data are updated by the request to the UniFi controller. A _0_ value is disables the cache processes for queries that not contain non-zero value into request's _cache\_max\_age_ parameter.

Refer to the **-c** option in UniFi Miner Guide for the cache process information.

##### UniFiLocation [ _https://localhost:8443_ ]
Controller interface location.

Refer to the **-l** option in UniFi Miner Guide for more information.

##### UniFiVersion [ _v5_ ]
UniFi controller version.

Refer to the **-v** option in UniFi Miner Guide for more information.

##### UniFiUser [ _admin_ ]
Account name, which used to the access to the API controller.

Refer to the **-u** option in UniFi Miner Guide for more information.

##### UniFiPass [ _ubnt_ ]
Password of account, which used to the access to the API controller.

Refer to the **-p** option in UniFi Miner Guide for more information.

##### DebugLevel [ _0_ ]
Debugging verbosity.

Please note that the value other than 0, significantly increases the response time.

Refer to the **-d** option in UniFi Miner Guide for more information.

##### JsonOutput[ _pretty_ ]
JSON stringify method

Refer to: **-j** command line option description in the UniFi Miner 1.3.0 Guide

##### Action [ _discovery_ ]
The group operation or action applied to the object for which they is not explicitly specified.

Refer to the **-a** option in UniFi Miner Guide for more information.

##### ObjectType [ _wlan_ ]
The type of object to which the group operation or action applied, if its not explicitly defined.

Refer to the **-o** option in UniFi Miner Guide for more information.

##### SiteName [ _default_ ]
Default site name.

UniFi site name, used in the case if its not specified in the query.

Refer to the **-s** option in UniFi Miner Guide for more information.

##### NullChar [ _''_ ]
Substitute for null-value of result.

Refer to the **-n** option in UniFi Miner Guide for more information.

## Script using
Making query to UniFi Proxy and taking results performed through TCP-session. Query parameters are similar to those used in UniFi Miner, but separated by a comma and listed in a certain order:
  
    _[action],[object_type],[sitename],[key],[id or mac],[null_replacer],[cache_max_age]_

Any parameter is not required and can take the default values, defined in the UniFi Proxy configuration file  If you won't to specify a value for an parameter - just delete it, leaving the framing delimiters - commas.

Notice that into the _id_ field you can specify the object's internal ID or MAC-address of UniFi network device. MAC can be used only with UniFi controller _v4_, and in that case request can be done faster.

The easiest way to make a request to the UniFi Proxy is using _netcat_ utility:

    echo "get,uap,default,name,<id_or_mac_of_uap>" | nc 127.0.0.1 8448 -q 1

Please note that the UniFi Proxy waits for the next request and do not close a session. Netcat, if used without _-q_ option, do not close the connection too. Hence - the session with the server is never completed. This implementation allows to accelerate server work, using the requests stream processing .

The second of difficulty is using a special utility [unifi_proxy_get](https://raw.githubusercontent.com/zbx-sadman/unifi_proxy/master/src/unifi_proxy_get.c):

    ./unifi_proxy_get 127.0.0.1 8448 "discovery,uap"

The difficulty lies in the fact that it must be compiled first: 

    gcc unifi_proxy_get.c -o unifi_proxy_get

## Integration to monitoring system
### Zabbix
As in the case with UniFi Miner, Proxy can be integrated in Zabbix via Agent's directives UserParameter (choose one below):

    # (1) Using netcat utility
    UserParameter=unifi.proxy[*],echo "$1,$2,$3,$4,$5,$6,$7" | nc 127.0.0.1 8448 -q 1

    # (2) Using unifi_proxy_get utility
    UserParameter=unifi.proxy[*], /usr/local/bin/zabbix/unifi_proxy_get 127.0.0.1 8448 "$1,$2,$3,$4,$5,$6,$7"

However, there is a third way with UniFi Proxy, which offer the highest speed and made minimal load on the system - using a loadable module Zabbix. To use it, you must:

1. Download the source code Zabbix to linux box and unzip them;
2. Execute the `./configure` command into Zabbix source tree without any options. Some program files that needed for further work must be created;
3. Make directory _src/modules/unifi_ into the source tree;
4. Place to _src/modules/unifi_ файлы [_Makefile_](https://github.com/zbx-sadman/unifi_proxy/tree/master/src/modules) and [_unifi.c_](https://github.com/zbx-sadman/unifi_proxy/tree/master/src/modules) files, that designed for your Zabbix release;
5. Run the `make` command in the newly created directory;
6. Move created on the previous step binary file _unifi.so_ to the directory that is specified in the directive _LoadModulePath_ inside Zabbix-agent configuration file, and plug in module with directive _LoadModule=unifi.so_;
7. Add to _LoadModulePath_ dir loadable module configuration file - [_unifi.conf_](https://raw.githubusercontent.com/zbx-sadman/unifi_proxy/master/usr/local/lib/zabbix/unifi.conf);
8. Edit its, specifying actual data into the directives _UniFiProxyServer_ and _UniFiProxyPort_;
9. If need - make the owner of the _unifi.so_ and _unifi.conf_ files user account which used the Zabbix-agent;
10. Restart Zabbix-agent;
11. Check the module worked: `zabbix_agentd -t "unifi.proxy[discovery,wlan]"`;
12. On success - use the key into Zabbix's data elements with suitable parameter values.

Note that the loadable module may be used for both Zabbix-agent and Zabbix-server. The sequence of steps for preparing to use _unifi.so_ with Zabbix-server is similar, except step 11 - checking of the module work can be done with using in Data Item only.