

macos 


```
➜  workspace mkdir fibos
➜  workspace cd fibos
➜  fibos git clone https://github.com/FIBOSIO/samples
Cloning into 'samples'...
remote: Counting objects: 66, done.
remote: Compressing objects: 100% (48/48), done.
remote: Total 66 (delta 19), reused 47 (delta 13), pack-reused 0
Unpacking objects: 100% (66/66), done.
➜  fibos cd samples 
➜  samples git:(master) ll
total 16
-rw-r--r--  1 wanghaisheng  staff  361  8 11 15:01 README.md
drwxr-xr-x  3 wanghaisheng  staff   96  8 11 15:01 TestNet
drwxr-xr-x  9 wanghaisheng  staff  288  8 11 15:01 fibos_auth
drwxr-xr-x  4 wanghaisheng  staff  128  8 11 15:01 fibos_eos
drwxr-xr-x  4 wanghaisheng  staff  128  8 11 15:01 hello_fibos
drwxr-xr-x  4 wanghaisheng  staff  128  8 11 15:01 hello_mongoDB
-rw-r--r--  1 wanghaisheng  staff  145  8 11 15:01 package.json
➜  samples git:(master) mkdir hello_fibos
mkdir: hello_fibos: File exists
➜  samples git:(master) ll
total 16
-rw-r--r--  1 wanghaisheng  staff  361  8 11 15:01 README.md
drwxr-xr-x  3 wanghaisheng  staff   96  8 11 15:01 TestNet
drwxr-xr-x  9 wanghaisheng  staff  288  8 11 15:01 fibos_auth
drwxr-xr-x  4 wanghaisheng  staff  128  8 11 15:01 fibos_eos
drwxr-xr-x  4 wanghaisheng  staff  128  8 11 15:01 hello_fibos
drwxr-xr-x  4 wanghaisheng  staff  128  8 11 15:01 hello_mongoDB
-rw-r--r--  1 wanghaisheng  staff  145  8 11 15:01 package.json
➜  samples git:(master) cd hello_fibos 
➜  hello_fibos git:(master) ll
total 0
drwxr-xr-x  9 wanghaisheng  staff  288  8 11 15:01 fibos_client
drwxr-xr-x  3 wanghaisheng  staff   96  8 11 15:01 start_fibos
➜  hello_fibos git:(master) fibos node.js
[2] No such file or directory
➜  hello_fibos git:(master) fibos start_fibos/node.js 
2018-08-11T07:02:59.244 thread-0   http_plugin.cpp:344           plugin_initialize    ] configured http to listen on 127.0.0.1:8888
2018-08-11T07:02:59.244 thread-0   chain_plugin.cpp:271          plugin_initialize    ] initializing chain plugin
2018-08-11T07:02:59.244 thread-0   chain_plugin.cpp:508          plugin_initialize    ] Starting up fresh blockchain with default genesis state.
2018-08-11T07:03:00.002 thread-0   net_plugin.cpp:2905           plugin_initialize    ] Initialize net plugin
2018-08-11T07:03:00.002 thread-0   net_plugin.cpp:2930           plugin_initialize    ] host: 0.0.0.0 port: 9876 
2018-08-11T07:03:00.002 thread-0   net_plugin.cpp:3000           plugin_initialize    ] my node_id is a5e7a5b1cbb48d5a5a995ad88d1e957904975f6622d376c647ceb86b4d5d2357
2018-08-11T07:03:00.015 thread-1   http_plugin.cpp:401           plugin_startup       ] start listening for http requests
2018-08-11T07:03:00.016 thread-1   http_plugin.cpp:408           plugin_startup       ] http service failed to start: Address already in use
2018-08-11T07:03:00.413 thread-1   eosapp.cpp:254                fibos_main           ] Address already in use
➜  hello_fibos git:(master) subl .
2018-08-11 15:03:34.432 subl[41715:6050785] *** Terminating app due to uncaught exception 'NSInvalidReceivePortException', reason: 'connection went invalid while waiting for a reply because a mach port died'
*** First throw call stack:
(
	0   CoreFoundation                      0x00007fff29a4d32b __exceptionPreprocess + 171
	1   libobjc.A.dylib                     0x00007fff50bb7c76 objc_exception_throw + 48
	2   CoreFoundation                      0x00007fff29adedcd +[NSException raise:format:] + 205
	3   Foundation                          0x00007fff2bb300ad -[NSConnection sendInvocation:internal:] + 2134
	4   Foundation                          0x00007fff2bb2f1b7 -[NSDistantObject methodSignatureForSelector:] + 562
	5   CoreFoundation                      0x00007fff299c3417 ___forwarding___ + 343
	6   CoreFoundation                      0x00007fff299c3238 _CF_forwarding_prep_0 + 120
	7   subl                                0x000000010c1d70ea main + 1386
	8   subl                                0x000000010c1d6b74 start + 52
)
libc++abi.dylib: terminating with uncaught exception of type NSException
[1]    41715 abort      subl .
➜  hello_fibos git:(master) mate .
➜  hello_fibos git:(master) fibos start_fibos/node.js
2018-08-11T07:05:41.764 thread-0   http_plugin.cpp:344           plugin_initialize    ] configured http to listen on 0.0.0.0:8899
2018-08-11T07:05:41.766 thread-0   chain_plugin.cpp:271          plugin_initialize    ] initializing chain plugin
2018-08-11T07:05:41.770 thread-0   chain_plugin.cpp:580          plugin_initialize    ] 3190000 block_log_exception: Block log exception
Block log was not setup properly with genesis information.
    {}
    thread-0  block_log.cpp:475 extract_genesis_state
libc++abi.dylib: terminating with uncaught exception of type eosio::chain::block_log_exception
[1]    41793 abort (core dumped)  fibos start_fibos/node.js
➜  hello_fibos git:(master) ✗ mate .                   
按照下面的内容修改node.js文件
开发过程中如果需要重置环境数据，可以使用下面的配置:
fibos.load("chain", {
    "delete-all-blocks": true
});


➜  hello_fibos git:(master) ✗ fibos start_fibos/node.js
2018-08-11T07:10:29.843 thread-0   http_plugin.cpp:344           plugin_initialize    ] configured http to listen on 0.0.0.0:8899
2018-08-11T07:10:29.845 thread-0   chain_plugin.cpp:271          plugin_initialize    ] initializing chain plugin
2018-08-11T07:10:29.846 thread-0   chain_plugin.cpp:408          plugin_initialize    ] Deleting state database and blocks
2018-08-11T07:10:29.953 thread-0   chain_plugin.cpp:508          plugin_initialize    ] Starting up fresh blockchain with default genesis state.
2018-08-11T07:10:30.542 thread-0   net_plugin.cpp:2905           plugin_initialize    ] Initialize net plugin
2018-08-11T07:10:30.542 thread-0   net_plugin.cpp:2930           plugin_initialize    ] host: 0.0.0.0 port: 9876 
2018-08-11T07:10:30.542 thread-0   net_plugin.cpp:3000           plugin_initialize    ] my node_id is 4c5e032a5a4a3485605fb86aec9c707225e6bce7659f18d109aba697a0005889
2018-08-11T07:10:30.557 thread-1   http_plugin.cpp:401           plugin_startup       ] start listening for http requests
2018-08-11T07:10:30.565 thread-1   controller.cpp:1287           startup              ] No head block in fork db, perhaps we need to replay
2018-08-11T07:10:30.566 thread-1   controller.cpp:319            initialize_fork_db   ]  Initializing new blockchain with genesis state                  
2018-08-11T07:10:30.603 thread-1   chain_plugin.cpp:596          plugin_startup       ] starting chain in read/write mode
2018-08-11T07:10:30.603 thread-1   chain_plugin.cpp:600          plugin_startup       ] Blockchain started; head block is #1, genesis timestamp is 2018-06-01T12:00:00.000
2018-08-11T07:10:30.603 thread-1   net_plugin.cpp:3013           plugin_startup       ] starting listener, max clients is 25
2018-08-11T07:10:30.603 thread-1   chain_api_plugin.cpp:75       plugin_startup       ] starting chain_api_plugin
2018-08-11T07:10:30.603 thread-1   http_plugin.cpp:447           add_handler          ] add api url: /v1/chain/abi_bin_to_json
2018-08-11T07:10:30.603 thread-1   http_plugin.cpp:447           add_handler          ] add api url: /v1/chain/abi_json_to_bin
2018-08-11T07:10:30.603 thread-1   http_plugin.cpp:447           add_handler          ] add api url: /v1/chain/get_abi
2018-08-11T07:10:30.603 thread-1   http_plugin.cpp:447           add_handler          ] add api url: /v1/chain/get_account
2018-08-11T07:10:30.603 thread-1   http_plugin.cpp:447           add_handler          ] add api url: /v1/chain/get_block
2018-08-11T07:10:30.603 thread-1   http_plugin.cpp:447           add_handler          ] add api url: /v1/chain/get_block_header_state
2018-08-11T07:10:30.603 thread-1   http_plugin.cpp:447           add_handler          ] add api url: /v1/chain/get_code
2018-08-11T07:10:30.603 thread-1   http_plugin.cpp:447           add_handler          ] add api url: /v1/chain/get_currency_balance
2018-08-11T07:10:30.603 thread-1   http_plugin.cpp:447           add_handler          ] add api url: /v1/chain/get_currency_stats
2018-08-11T07:10:30.603 thread-1   http_plugin.cpp:447           add_handler          ] add api url: /v1/chain/get_info
2018-08-11T07:10:30.604 thread-1   http_plugin.cpp:447           add_handler          ] add api url: /v1/chain/get_producer_schedule
2018-08-11T07:10:30.604 thread-1   http_plugin.cpp:447           add_handler          ] add api url: /v1/chain/get_producers
2018-08-11T07:10:30.604 thread-1   http_plugin.cpp:447           add_handler          ] add api url: /v1/chain/get_raw_code_and_abi
2018-08-11T07:10:30.604 thread-1   http_plugin.cpp:447           add_handler          ] add api url: /v1/chain/get_required_keys
2018-08-11T07:10:30.604 thread-1   http_plugin.cpp:447           add_handler          ] add api url: /v1/chain/get_scheduled_transactions
2018-08-11T07:10:30.604 thread-1   http_plugin.cpp:447           add_handler          ] add api url: /v1/chain/get_table_rows
2018-08-11T07:10:30.604 thread-1   http_plugin.cpp:447           add_handler          ] add api url: /v1/chain/push_block
2018-08-11T07:10:30.604 thread-1   http_plugin.cpp:447           add_handler          ] add api url: /v1/chain/push_transaction
2018-08-11T07:10:30.604 thread-1   http_plugin.cpp:447           add_handler          ] add api url: /v1/chain/push_transactions
2018-08-11T07:10:30.604 thread-1   history_api_plugin.cpp:38     plugin_startup       ] starting history_api_plugin
2018-08-11T07:10:30.604 thread-1   http_plugin.cpp:447           add_handler          ] add api url: /v1/history/get_actions
2018-08-11T07:10:30.604 thread-1   http_plugin.cpp:447           add_handler          ] add api url: /v1/history/get_controlled_accounts
2018-08-11T07:10:30.604 thread-1   http_plugin.cpp:447           add_handler          ] add api url: /v1/history/get_key_accounts
2018-08-11T07:10:30.604 thread-1   http_plugin.cpp:447           add_handler          ] add api url: /v1/history/get_transaction
2018-08-11T07:10:30.604 thread-1   producer_plugin.cpp:648       plugin_startup       ] producer plugin:  plugin_startup() begin
2018-08-11T07:10:30.604 thread-1   producer_plugin.cpp:666       plugin_startup       ] Launching block production for 1 producers at 2018-08-11T07:10:30.604.
2018-08-11T07:10:30.611 thread-1   producer_plugin.cpp:678       plugin_startup       ] producer plugin:  plugin_startup() end
2018-08-11T07:10:31.001 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 00000002cdf94aa4... #2 @ 2018-08-11T07:10:31.000 signed by eosio [trxs: 0, lib: 0, confirmed: 0]
2018-08-11T07:10:31.500 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 00000003eb2e5d88... #3 @ 2018-08-11T07:10:31.500 signed by eosio [trxs: 0, lib: 2, confirmed: 0]
2018-08-11T07:10:32.005 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 00000004e5d7573a... #4 @ 2018-08-11T07:10:32.000 signed by eosio [trxs: 0, lib: 3, confirmed: 0]
2018-08-11T07:10:32.504 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 00000005e92c62ce... #5 @ 2018-08-11T07:10:32.500 signed by eosio [trxs: 0, lib: 4, confirmed: 0]
2018-08-11T07:10:33.005 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 00000006f9c3645d... #6 @ 2018-08-11T07:10:33.000 signed by eosio [trxs: 0, lib: 5, confirmed: 0]
2018-08-11T07:10:33.503 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000000737abacb1... #7 @ 2018-08-11T07:10:33.500 signed by eosio [trxs: 0, lib: 6, confirmed: 0]
2018-08-11T07:10:34.002 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000000813eb8546... #8 @ 2018-08-11T07:10:34.000 signed by eosio [trxs: 0, lib: 7, confirmed: 0]
2018-08-11T07:10:34.504 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 00000009474f1d0e... #9 @ 2018-08-11T07:10:34.500 signed by eosio [trxs: 0, lib: 8, confirmed: 0]
2018-08-11T07:10:35.002 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000000acb84b406... #10 @ 2018-08-11T07:10:35.000 signed by eosio [trxs: 0, lib: 9, confirmed: 0]
2018-08-11T07:10:35.500 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000000bc8edbf88... #11 @ 2018-08-11T07:10:35.500 signed by eosio [trxs: 0, lib: 10, confirmed: 0]
2018-08-11T07:10:36.005 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000000cc3bff3eb... #12 @ 2018-08-11T07:10:36.000 signed by eosio [trxs: 0, lib: 11, confirmed: 0]
2018-08-11T07:10:36.504 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000000d8da4e939... #13 @ 2018-08-11T07:10:36.500 signed by eosio [trxs: 0, lib: 12, confirmed: 0]
2018-08-11T07:10:37.005 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000000e9f3ccb0e... #14 @ 2018-08-11T07:10:37.000 signed by eosio [trxs: 0, lib: 13, confirmed: 0]
2018-08-11T07:10:37.503 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000000faabda000... #15 @ 2018-08-11T07:10:37.500 signed by eosio [trxs: 0, lib: 14, confirmed: 0]
2018-08-11T07:10:38.002 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 00000010057d3968... #16 @ 2018-08-11T07:10:38.000 signed by eosio [trxs: 0, lib: 15, confirmed: 0]
2018-08-11T07:10:38.503 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 00000011d99b2594... #17 @ 2018-08-11T07:10:38.500 signed by eosio [trxs: 0, lib: 16, confirmed: 0]
2018-08-11T07:10:39.003 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 00000012f5420641... #18 @ 2018-08-11T07:10:39.000 signed by eosio [trxs: 0, lib: 17, confirmed: 0]
2018-08-11T07:10:39.505 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 00000013e16583ce... #19 @ 2018-08-11T07:10:39.500 signed by eosio [trxs: 0, lib: 18, confirmed: 0]
2018-08-11T07:10:40.004 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 000000140f511861... #20 @ 2018-08-11T07:10:40.000 signed by eosio [trxs: 0, lib: 19, confirmed: 0]
2018-08-11T07:10:40.504 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 000000152c62b8ba... #21 @ 2018-08-11T07:10:40.500 signed by eosio [trxs: 0, lib: 20, confirmed: 0]
2018-08-11T07:10:41.002 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 00000016d59921bf... #22 @ 2018-08-11T07:10:41.000 signed by eosio [trxs: 0, lib: 21, confirmed: 0]
2018-08-11T07:10:41.502 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000001785cf33f2... #23 @ 2018-08-11T07:10:41.500 signed by eosio [trxs: 0, lib: 22, confirmed: 0]
2018-08-11T07:10:42.004 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 000000188b560adc... #24 @ 2018-08-11T07:10:42.000 signed by eosio [trxs: 0, lib: 23, confirmed: 0]
2018-08-11T07:10:42.502 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 000000190bf404cb... #25 @ 2018-08-11T07:10:42.500 signed by eosio [trxs: 0, lib: 24, confirmed: 0]
2018-08-11T07:10:43.005 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000001a2f933877... #26 @ 2018-08-11T07:10:43.000 signed by eosio [trxs: 0, lib: 25, confirmed: 0]
2018-08-11T07:10:43.505 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000001bd84ad91f... #27 @ 2018-08-11T07:10:43.500 signed by eosio [trxs: 0, lib: 26, confirmed: 0]
2018-08-11T07:10:44.004 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000001c38fab93c... #28 @ 2018-08-11T07:10:44.000 signed by eosio [trxs: 0, lib: 27, confirmed: 0]
2018-08-11T07:10:44.504 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000001d459f645a... #29 @ 2018-08-11T07:10:44.500 signed by eosio [trxs: 0, lib: 28, confirmed: 0]
2018-08-11T07:10:45.003 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000001e689db1ff... #30 @ 2018-08-11T07:10:45.000 signed by eosio [trxs: 0, lib: 29, confirmed: 0]
2018-08-11T07:10:45.501 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000001fae8fe024... #31 @ 2018-08-11T07:10:45.500 signed by eosio [trxs: 0, lib: 30, confirmed: 0]
2018-08-11T07:10:46.001 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 000000203d5768bb... #32 @ 2018-08-11T07:10:46.000 signed by eosio [trxs: 0, lib: 31, confirmed: 0]
2018-08-11T07:10:46.503 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 000000210f92a845... #33 @ 2018-08-11T07:10:46.500 signed by eosio [trxs: 0, lib: 32, confirmed: 0]
2018-08-11T07:10:47.005 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 00000022046dd6a9... #34 @ 2018-08-11T07:10:47.000 signed by eosio [trxs: 0, lib: 33, confirmed: 0]
2018-08-11T07:10:47.503 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 00000023fe0c815e... #35 @ 2018-08-11T07:10:47.500 signed by eosio [trxs: 0, lib: 34, confirmed: 0]
2018-08-11T07:10:48.003 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 00000024b54a42ec... #36 @ 2018-08-11T07:10:48.000 signed by eosio [trxs: 0, lib: 35, confirmed: 0]
2018-08-11T07:10:48.505 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 00000025e4483660... #37 @ 2018-08-11T07:10:48.500 signed by eosio [trxs: 0, lib: 36, confirmed: 0]
2018-08-11T07:10:49.003 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 000000265f7a9a23... #38 @ 2018-08-11T07:10:49.000 signed by eosio [trxs: 0, lib: 37, confirmed: 0]
2018-08-11T07:10:49.503 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000002744fec4c6... #39 @ 2018-08-11T07:10:49.500 signed by eosio [trxs: 0, lib: 38, confirmed: 0]
2018-08-11T07:10:50.002 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 00000028d9e776ed... #40 @ 2018-08-11T07:10:50.000 signed by eosio [trxs: 0, lib: 39, confirmed: 0]
2018-08-11T07:10:50.505 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 00000029962abec0... #41 @ 2018-08-11T07:10:50.500 signed by eosio [trxs: 0, lib: 40, confirmed: 0]
2018-08-11T07:10:51.005 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000002a7b2e9a45... #42 @ 2018-08-11T07:10:51.000 signed by eosio [trxs: 0, lib: 41, confirmed: 0]
2018-08-11T07:10:51.506 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000002b08eaba7a... #43 @ 2018-08-11T07:10:51.500 signed by eosio [trxs: 0, lib: 42, confirmed: 0]
2018-08-11T07:10:52.003 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000002ca20db8cb... #44 @ 2018-08-11T07:10:52.000 signed by eosio [trxs: 0, lib: 43, confirmed: 0]
2018-08-11T07:10:52.506 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000002d2300dce6... #45 @ 2018-08-11T07:10:52.500 signed by eosio [trxs: 0, lib: 44, confirmed: 0]
2018-08-11T07:10:53.005 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000002ef15cf443... #46 @ 2018-08-11T07:10:53.000 signed by eosio [trxs: 0, lib: 45, confirmed: 0]
2018-08-11T07:10:53.503 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000002f54230b12... #47 @ 2018-08-11T07:10:53.500 signed by eosio [trxs: 0, lib: 46, confirmed: 0]
2018-08-11T07:10:54.006 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 00000030c49c8641... #48 @ 2018-08-11T07:10:54.000 signed by eosio [trxs: 0, lib: 47, confirmed: 0]
2018-08-11T07:10:54.504 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 000000319d9f0f15... #49 @ 2018-08-11T07:10:54.500 signed by eosio [trxs: 0, lib: 48, confirmed: 0]
2018-08-11T07:10:55.005 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 000000324483f1cc... #50 @ 2018-08-11T07:10:55.000 signed by eosio [trxs: 0, lib: 49, confirmed: 0]
2018-08-11T07:10:55.503 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000003386003b53... #51 @ 2018-08-11T07:10:55.500 signed by eosio [trxs: 0, lib: 50, confirmed: 0]
2018-08-11T07:10:56.004 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 00000034cbbfb95c... #52 @ 2018-08-11T07:10:56.000 signed by eosio [trxs: 0, lib: 51, confirmed: 0]
2018-08-11T07:10:56.505 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000003536b0f31f... #53 @ 2018-08-11T07:10:56.500 signed by eosio [trxs: 0, lib: 52, confirmed: 0]
2018-08-11T07:10:57.002 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 00000036005c5ce1... #54 @ 2018-08-11T07:10:57.000 signed by eosio [trxs: 0, lib: 53, confirmed: 0]
2018-08-11T07:10:57.505 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 00000037c4c556f6... #55 @ 2018-08-11T07:10:57.500 signed by eosio [trxs: 0, lib: 54, confirmed: 0]
2018-08-11T07:10:58.006 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000003880fcbf07... #56 @ 2018-08-11T07:10:58.000 signed by eosio [trxs: 0, lib: 55, confirmed: 0]
2018-08-11T07:10:58.504 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000003949741c3d... #57 @ 2018-08-11T07:10:58.500 signed by eosio [trxs: 0, lib: 56, confirmed: 0]
2018-08-11T07:10:59.003 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000003aaf88952b... #58 @ 2018-08-11T07:10:59.000 signed by eosio [trxs: 0, lib: 57, confirmed: 0]
2018-08-11T07:10:59.504 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000003b3209157c... #59 @ 2018-08-11T07:10:59.500 signed by eosio [trxs: 0, lib: 58, confirmed: 0]
2018-08-11T07:11:00.005 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000003ccece67a6... #60 @ 2018-08-11T07:11:00.000 signed by eosio [trxs: 0, lib: 59, confirmed: 0]
2018-08-11T07:11:00.503 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000003d0b7520ee... #61 @ 2018-08-11T07:11:00.500 signed by eosio [trxs: 0, lib: 60, confirmed: 0]
2018-08-11T07:11:01.003 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000003e5e4f47a4... #62 @ 2018-08-11T07:11:01.000 signed by eosio [trxs: 0, lib: 61, confirmed: 0]
2018-08-11T07:11:01.505 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000003fbfac08ba... #63 @ 2018-08-11T07:11:01.500 signed by eosio [trxs: 0, lib: 62, confirmed: 0]
2018-08-11T07:11:02.004 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000004015c2ab2a... #64 @ 2018-08-11T07:11:02.000 signed by eosio [trxs: 0, lib: 63, confirmed: 0]
2018-08-11T07:11:02.505 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000004114b349f8... #65 @ 2018-08-11T07:11:02.500 signed by eosio [trxs: 0, lib: 64, confirmed: 0]
2018-08-11T07:11:03.004 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000004200ea0d3d... #66 @ 2018-08-11T07:11:03.000 signed by eosio [trxs: 0, lib: 65, confirmed: 0]
2018-08-11T07:11:03.501 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 000000432f019e62... #67 @ 2018-08-11T07:11:03.500 signed by eosio [trxs: 0, lib: 66, confirmed: 0]
2018-08-11T07:11:04.005 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 00000044716fe5c6... #68 @ 2018-08-11T07:11:04.000 signed by eosio [trxs: 0, lib: 67, confirmed: 0]
2018-08-11T07:11:04.504 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 000000452584c5b3... #69 @ 2018-08-11T07:11:04.500 signed by eosio [trxs: 0, lib: 68, confirmed: 0]
2018-08-11T07:11:05.005 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 000000469eaf93ba... #70 @ 2018-08-11T07:11:05.000 signed by eosio [trxs: 0, lib: 69, confirmed: 0]
2018-08-11T07:11:05.505 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 000000470d08336d... #71 @ 2018-08-11T07:11:05.500 signed by eosio [trxs: 0, lib: 70, confirmed: 0]
2018-08-11T07:11:06.005 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 000000486114a6e7... #72 @ 2018-08-11T07:11:06.000 signed by eosio [trxs: 0, lib: 71, confirmed: 0]
2018-08-11T07:11:06.503 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 00000049ef9efd06... #73 @ 2018-08-11T07:11:06.500 signed by eosio [trxs: 0, lib: 72, confirmed: 0]
2018-08-11T07:11:07.005 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000004a17c56028... #74 @ 2018-08-11T07:11:07.000 signed by eosio [trxs: 0, lib: 73, confirmed: 0]
2018-08-11T07:11:07.504 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000004b2365f19e... #75 @ 2018-08-11T07:11:07.500 signed by eosio [trxs: 0, lib: 74, confirmed: 0]
2018-08-11T07:11:08.005 thread-1   producer_plugin.cpp:1235      produce_block        ] Produced block 0000004c13e72aea... #76 @ 2018-08-11T07:11:08.000 signed by eosio [trxs: 0, lib: 75, confirmed: 0]
2
```