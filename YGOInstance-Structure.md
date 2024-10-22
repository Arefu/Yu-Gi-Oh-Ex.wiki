Inside WinMain there is a a byte array that's about 3000 odd bytes long and passed between quite a few different functions.

I've assumed this is actually a struct, since it's that long, I can't really hope to index every property with a proper name, but I am still going to take a rough stab at it.


`0x1408CA6A0` Sets up most of the internal structure of it, it mostly just seems to be a Struct that holds all the information relating to the current window, various callbacks for Steam related functions, VFTables for different parts of the game.

The rough C style structure of it should be like this;
```cpp
struct __unaligned __declspec(align(2)) YGOInstance
{
  void *WIN32_VFTable;
  BYTE appReady;
  bool internalQuitReady;
  byte gapB[5];
  _Mtx_t Mutex;
  bool doesNeedCursor;
  bool doesNeedToLoadCursor;
  bool isMainMessagePumpRunning;
  BYTE gap1B[5];
  _Mtx_t unk__Mtx_t;
  BYTE gap[56];
  WORD unk_bool_01;
  _BYTE gap62[6];
  YGOInstance::Settings::Window WindowSettings;
  byte gap2[57];
  YGOInstance::Settings::App AppSettings;
};
```

The gaps should be taken with a grain of salt, and to re-iterate all names are my own through what I infer using IDA or other debugging tools.

This structure isn't what is used when in a duel, that will be documented elsewhere when I get to that, for now you can see the rough outline inside the Cheat Table as part of the repository.