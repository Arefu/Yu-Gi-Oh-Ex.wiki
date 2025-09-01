Inside WinMain there is a a byte array that's about 3000 odd bytes long and passed between quite a few different functions.

I've assumed this is actually a struct, since it's that long, I can't really hope to index every property with a proper name, but I am still going to take a rough stab at it.


`0x1408CA6A0` Sets up most of the internal structure of it, it mostly just seems to be a Struct that holds all the information relating to the current window, various callbacks for Steam related functions, VFTables for different parts of the game.

The rough C style structure of it should be like this;
```cpp
struct __unaligned __declspec(align(1)) YGOInstance
{
  void *WIN32_VFTable;
  WORD appReady;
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
  byte gap2[64];
  YGOInstance::Settings::App AppSettings;
};
```


The `YGOInstance::Settings::Window` struct is defined as below;

```cpp
struct YGOInstance::Settings::Window
{
  WINDOWPLACEMENT lpwndpl;
  HANDLE windowHandle;
  HINSTANCE hInstance;
};
```

The `YGOInstance::Settings::App` struct is defined as below;

```cpp
struct YGOInstance::Settings::App
{
  Popcorn::Core::VFTable *PopCorn_VFTable;
  DWORD _ThreadIdentifer;
  WORD _ThreadResultHandle;
  WORD field_E;
  HANDLE _ThreadHandle;
  BYTE _ThreadSuspended;
  char unk;
  WORD threadMutex;
  WORD field_18;
  WORD field_1E;
  _Mtx_t UNK_Mtx_01;
  BYTE windowInitialized;
  BYTE field_19;
  WORD field_26;
  _Mtx_t d;
  BYTE field_28;
  char *ThreadName;
  char dataBuffer_mutexList;
  char field_49;
  char field_4A;
  char field_4B;
  char field_4C;
  char field_4D;
  char field_4E;
  char field_4F;
  char field_50;
  char field_51;
  char field_52;
  char field_53;
  char field_54;
  char field_55;
  char field_56;
  char field_57;
  char field_58;
  char field_59;
  char field_5A;
  char field_5B;
  char field_5C;
  char field_5D;
  char field_5E;
  char field_5F;
  char field_60;
  char field_61;
  char field_62;
  char field_63;
  char field_64;
  char field_65;
  char field_66;
  char field_67;
  char field_68;
  char field_69;
  char field_6A;
  char field_6B;
  char field_6C;
  char field_6D;
  char field_6E;
  char field_6F;
  char *_ThreadName;
  __int64 field_78;
  _BYTE gap79[47];
  UNK_ObjectStruct field_C4;
  char internal_SoundProcessor;
  __declspec(align(8)) char internal_LiveManager;
  _BYTE gapC9[170];
  _BYTE gapfC9[85];
  _BYTE gadpfC9[32];
  QWORD df;
  byte fe[9];
  _BYTE gaddpfC9[42];
  _BYTE gapdC9[340];
  __unaligned __declspec(align(1)) __int32 field_371;
  __unaligned __declspec(align(1)) __int32 field_375;
  __unaligned __declspec(align(1)) __int32 field_379;
  char internal_WidgetDialog;
  char internal_UpdateManager;
  WidgetBase_VFTable internal_WidetBase;
};
```

The gaps should be taken with a grain of salt, and to re-iterate all names are my own through what I infer using IDA or other debugging tools.

This structure isn't what is used when in a duel, that will be documented elsewhere when I get to that, for now you can see the rough outline inside the Cheat Table as part of the repository.