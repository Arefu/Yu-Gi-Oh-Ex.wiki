# 0x14005D120 - Get_NumberOfCardsAllowedInHand(int a1)

```cpp
__int64 __fastcall Get_NumberOfCardsAllowedInHand(int a1)
{
  int v2; // ebx
  int v3; // esi
  int v4; // r11d
  int v5; // r14d
  int v6; // edi
  int v7; // esi
  int v8; // ebp

  v2 = 0;
  if ( sub_14081A800(5121) ) //Infinite Cards
    v3 = sub_140014450(-1, 0x1401u, 0, 18, -1, 0, 0, 2);
  else
    v3 = 0;
  v5 = sub_140052BA0(a1, 13, 5535);
  v6 = 0xFFFF;
  if ( v3 <= 0 )
    v6 = 6;
  if ( v5 > v4 )
    v6 = 7;
  if ( v5 <= v4 )
    v5 = v4;
  if ( sub_14081A800(6144) ) //Enervating Mist
    v7 = sub_140014450(1 - a1, 0x1800u, 1 - a1, 18, -1, 0, 0, 2);
  else
    v7 = 0;
  if ( v7 > v5 )
    v6 = 5;
  if ( v7 <= v5 )
    v7 = v5;
  if ( sub_14081A800(11009) ) //Silent Wobby
    v8 = sub_140014450(a1, 0x2B01u, a1, 18, -1, 0, 0, 2);
  else
    v8 = 0;
  if ( v8 > v7 )
    v6 = 3;
  if ( v8 <= v7 )
    v8 = v7;
  if ( sub_14081A800(12341) ) //Finite Cards
    v2 = sub_140014450(-1, 0x3035u, 0, 18, -1, 0, 0, 2);
  if ( v2 > v8 )
    return 3;
  return v6;
}
```

<sub>[Infinite Cards - 5121](https://www.db.yugioh-card.com/yugiohdb/card_search.action?ope=2&cid=5121), [Enervating Mist - 6144](https://www.db.yugioh-card.com/yugiohdb/card_search.action?ope=2&cid=6144), [Silent Wobby - 11009](https://www.db.yugioh-card.com/yugiohdb/card_search.action?ope=2&cid=11009), [Finite Cards - 12341](https://www.db.yugioh-card.com/yugiohdb/card_search.action?ope=2&cid=12341)</sub>


Currently I don't make changes, but there is a "re-implementation" of it in [Yu-Gi-Oh](https://github.com/Arefu/Yu-Gi-Oh-Ex/blob/main/Yu-Gi-Oh/Source/Detours/Game.cpp#L12)'s Detour Section


