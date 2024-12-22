Starting at `0x140ACF2E0` there is a 220 long list of XYZ Monsters and their respective summoning conditions. I've created my own structure with the assumed form of;

```cpp
struct YGO::Cards::XYZSummonRequirements
{
  [Cards](https://github.com/Arefu/Yu-Gi-Oh-Ex/wiki/Custom-Data-Types-%E2%80%90-Cards)_Card;]
  [YGO::Cards::CardEffectRestrictions](https://github.com/Arefu/Yu-Gi-Oh-Ex/wiki/Custom-Data-Types-%E2%80%90-YGO::Cards::CardEffectRestrictions) Requires;]
  __int16 Requires;
};
```