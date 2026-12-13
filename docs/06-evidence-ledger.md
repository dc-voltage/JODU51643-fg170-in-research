# 06 — Artifact Checksums & Analysis Ledger

All native binary analyses were performed in read-only static mode without modifying source artifacts.

| Artifact | SHA-256 | Analysis Type | Reference ID |
| --- | --- | --- | --- |
| `JODU51643_REL_31_00_00_S.ffw` | `b2f5f4c5d510379a842c05da5c0ddfb1036f63763ff74616f8b451c294414b67` | Verified unmodified | — |
| `backup_extracted/conf_28A91516B6CC.sec` | `358b0e3ffbd1842b593d2b076f710fc4faae44c3715792f0db712244042d0e0a` | Byte entropy inspection | `ev_990b444c4be9d5b91eec0a08bdb2aba11f7e732d5bdf8e413abf2991f7bd0497` |
| `usr/sbin/custom_at_server` | `1d4c3fd3537b9d7963a26725ca39091c52adb8532122ed1d8bb4f916dda256b7` | ELF dependencies | `ev_ff5e86cecde3cbcdf3e92aefda12b1131069503c623faf7727871a06e68c4a12` |
| `usr/sbin/custom_at_server` | `1d4c3fd3537b9d7963a26725ca39091c52adb8532122ed1d8bb4f916dda256b7` | Binary hardening | `ev_e06334a9fcc5c6251766eedeb36402ef820b5023a395e209cdab57e710cf63f1` |
| `usr/sbin/custom_at_server` | `1d4c3fd3537b9d7963a26725ca39091c52adb8532122ed1d8bb4f916dda256b7` | Static analysis (`127/181`) | `ev_decd359f1e3337cb2ca00a91c82a45175d63f05753e3138f51efd9aaf32dcde8` |
| `usr/sbin/sercomm_cwmp` | `4832bffe5f2d3dea5f31fb0ef5a4ebaa0102a4ec68a27e66434b667c9d7e0f2b` | Binary hardening | `ev_fef49413af3fbfecd2bf7441c126071b7b2c22fd4fbe7c6a8391dfa4f06f8a3d` |
| `usr/sbin/sercomm_cwmp` | `4832bffe5f2d3dea5f31fb0ef5a4ebaa0102a4ec68a27e66434b667c9d7e0f2b` | Static analysis (`642/851`) | `ev_689e6c35c5e6fdd861fa26caa0888e0d6b5452f52b2b4a31f499850405ac64f6` |
| `usr/sbin/sercomm_cml` | — | ELF dependencies | `ev_53a3c69b1ae210c2f57d364ea0b5608bff1c98028d32352843c70738aacf1b23` |
| `usr/sbin/sercomm_cml` | — | Binary hardening | `ev_d65cf065ba7228a911171cc6d036560e53dd17edde60d94d597571bba0f15782` |
| `usr/bin/fibo_at_client` | — | ELF dependencies | `ev_06175947e791cf87bd8ceef27bcd268f17c91c5ae8f57d34c0551fc7cc0a6222` |
| `usr/bin/fibo_at_client` | — | Binary hardening | `ev_39d19015c095a90014fec66ce9a828b1ded8e1a3f027a3d5dfc52705bef5c626` |
| `usr/www_Jio/sercomm_cgi` | — | ELF dependencies | `ev_4bba072b41cd1de6411931ea4a665fbe55c9224dd64d04afe394337f688ba0c6` |
| `usr/www_Jio/file_transfer.cgi` | — | ELF dependencies | `ev_ded2cad346db753c27d342c32e50c83f10ec258ca40e237b58216189cd8ab817` |
| `usr/www_Jio/www_wlan/login.cgi` | `16e9c9cfd85664bca2e780a0d728166b2bc71c0bd0f4e9568352e86c15b1656e` | Static analysis (`172/261`) | `ev_7b724f8f2e5f93d4a876bd70c28d2c0a827d10db3aa21b07759c5c3323dad845` |
| `usr/www_Jio/www_wlan/cellularInfo.cgi` | `4374736ae53610d35959991a9b89bdf70d412c4add8c853514159617338c8eb9` | Static analysis (`194/283`) | `ev_15bd681c0a274c5f96a26c8ab2ebd494e3486c91cf88e9b1ae3218f9d22fcc85` |
| `usr/www_Jio/www_wlan/deviceInfo.cgi` | — | ELF dependencies | `ev_2e273a5fb5ca68e8e23f4fba0a439118758b45343592a5ec6a2d1f847f4dff93` |
| `usr/www_Jio/www_wlan/cellularInfo.cgi` | `4374736ae53610d35959991a9b89bdf70d412c4add8c853514159617338c8eb9` | ELF dependencies | `ev_a62b5d1561eeafa7e4b2e3292ffb86b95c154ac2e3c1cdeba957a6ede987c64f` |
| `usr/www_Jio/www_wlan/deviceConfig.cgi` | — | ELF dependencies | `ev_7b0cc00007a8daf76c7c3b92bb98fe1243a713a3da54f5dc6438d78174063a3c` |
| `usr/www_Jio/www_wlan/sendSMS.cgi` | — | ELF dependencies | `ev_146ade659f65db7dfd66b4379bc97491cbaf69926dbfe0bd11afe627b3e26f74` |
| `usr/www_Jio/www_wlan/ethStatus.cgi` | — | ELF dependencies | `ev_47853169e51d35a5421cdf41e2cf893b3829dd7734e4acd501c4fc9873ce83fa` |
| `usr/www_Jio/www_wlan/esim_manager_jio_lpa.cgi` | — | ELF dependencies | `ev_020c1229a6bb6b9718a53ea45c0831d8eccb8cc3867ecb49d66358f7ee062e05` |
| `usr/sbin/sectool` | `e9388d795824343052a02b92e7dc3ed1b5ab8f25bde5278913e0808e77afb1a9` | Static analysis (`176/252`) | `ev_7549e314a0978273449cb2ff7ef3a3133f861f53f99497fd04c978b90210326b` |
| `usr/sbin/sercomm_son` | `95b4bdb1293700948c2a1a3aeacad65bc3414a32c99fe4f3195da853145ca7fb` | Static analysis (`474/693`) | `ev_3c36235bd05c7866a13d35a254f3a63189d9beca87f750e0934b3eb6d7cadb52` |
| `usr/sbin/rc` | `a06f8ca8981b29d892315435367d5e437226886912b97838fd6738306a7388b7` | Static analysis (`271/450`) | `ev_808336634ab273b269121f3200b92610e559c3e6d002991ddb7d7ac34e929cd5` |
| `usr/bin/sercomm_cli` | `9374bd1ab0911ef1ad13a7a94071b7f840aac6aa94189d383c41be0b7eb4a644` | Static analysis (`313/429`) | `ev_64803231a3e1424570a6976ea1c4fae5b257cbe63dacad0669f22fbcbf41df2d` |
| `usr/lib/librc_api.so` | `9ada9b1a4fb325149a2c47f029a527e21dcab66ba82f41f8fbe5dbba4bcac603` | Static analysis (`898/1121`) | `ev_a96fe7315aaa5cc33fca94236de882f7a7e7c319dc1f278693322422535c2887` |
