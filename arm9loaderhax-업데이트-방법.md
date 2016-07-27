arm9loaderhax 자체를 설치하는 것은 마더보드에 납땜이 된 기기의 NAND 칩의 펌웨어 파티션의 payload 파일을 설치하는 것입니다. 이 payload(페이로드)들은 거의 드물게 업데이트 되며 arm9loaderhax.bin을 SD카드에서 로딩하기 위해만 쓰입니다. 본 가이드 같은 경우에는 Luma3DS죠.

현재까지로서는 arm9loaderhax 자체는 업데이트가 한 번 밖에 되지 않았습니다.

예전 버전의 arm9loaderhax(가끔 "v1"이라고 언급되는데 SafeA9LHInstaller v1으로 설치되어서 그런 겁니다)는 [Delebile님의 첫번째 적용방식](https://github.com/delebile/arm9loaderhax)의 최신버전이었습니다.

새로운 버전의 arm9loaderhax는(가끔 "v2"라고 불리는데 SafeA9LHInstaller 또는 FIRM81으로 설치되었기 때문입니다. 펌웨어 버전 8.1파일을 이용하여 더 큰 페이로드를 실행할 수 있는 공간을 만들었습니다.) [Delebile님의 첫번째 적용방식](https://github.com/delebile/arm9loaderhax)의 [AuroraWright님의 파생된 방법](https://github.com/AuroraWright/arm9loaderhax)의 최신 버전을 사용합니다.

현 시기에서 업데이트를 함으로서 주어지는 장점은 크게 없고 미래의 arm9loaderhax.bin 파일들의 호환성을 위한 것입니다. 따라서 완전히 선택을 하나마나이죠.

CtrBootManager9 사용자분들께서는 arm9loaderhax v2와 호환이 가능한 [OperationNT414C님의 CtrBootManager의 파생버전](https://github.com/OperationNT414C/CtrBootManager/releases/tag/V7)을 사용하셔야만 합니다.

Screeninit(화면 켜짐) arm9loaderhax 페이로드들은 arm9loaderhax.bin에게 권한을 넘기기 전에 스크린을 켜고,(모든 arm9loaderhax.bin들과 작동이 되는 것을 확인하고) noscreeninit(화면 켜짐 없음) arm9loaderhax 페이로드들은 그렇지 않습니다. (arm9loaderhax.bin에게 밝기 같은 것을 조정하고 놔둡니다) 둘 중 아무거나 쓰셔도 됩니다. (본 가이드는 screeninit 페이로드 밖에 없었던 적이 있습니다)

**필요한 것**

* [data_input_v2.zip](https://plailect.github.io/Guide/data_input_v2.torrent) ([미러](https://mega.nz/#!RwUDVL5T!65gKJHAAVFk3R0jCA7zRFC5q5QTsL5CLoRUoqhET-WI)) ([미러](https://drive.google.com/open?id=0BzPfvjeuhqoDaU53U0MtSHlkTDA)) 최신 버전의 [arm9loaderhax](https://github.com/AuroraWright/arm9loaderhax/releases)
* 최신 버전의 [SafeA9LHInstaller](https://github.com/AuroraWright/SafeA9LHInstaller/releases)

*설명서*

1. SafeA9LHInstaller zip의 arm9loaderhax.bin을 SD카드의 /luma/payloads 폴더에 복사해주세요.
2. /luma/payloads 폴더의 arm9loaderhax.bin을 down_safea9lhinstaller.bin으로 이름을 바꾸어주세요.
3. data_input_v2.zip의 a9lh 폴더를 SD카드의 루트로 복사해주세요.
4. arm9loaderhax.zip의 payload_stage1.bin 과 payload_stage2.bin을 SD카드의 a9lh 폴더에 복사해주세요.
5. 3DS에 SD카드를 다시 넣어주세요.
6. 기기를 십자패드 ↓ 버튼을 누르면서 부팅하세요.
7. arm9loaderhax를 업데이트하기 위해 Select 버튼을 눌러주세요.
8. 기기의 전원을 끈 후 SD카드를 컴퓨터에 다시 넣어주세요.
9. SD카드 루트에 있는 a9lh 폴더를 지워주세요.
10. /luma/payloads폴더에 있는 down_safea9lhinstaller.bin을 지워주세요.
11. 3DS에 SD카드를 다시 삽입하시고 부팅하면 완료입니다.