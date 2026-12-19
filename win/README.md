# Windows 逕ｨ Kanata 險ｭ螳・

## 繝輔ぃ繧､繝ｫ

- `kanata-jis.kbd`: JIS 繧ｭ繝ｼ繝懊・繝・+ ChgKey (Scancode Map) 縺ｧ螟ｧ隘ｿ驟榊・蛹匁ｸ医∩縺ｮ迺ｰ蠅・髄縺代・
  macOS 迚・`mac/kanata-us.kbd` 縺ｮ遘ｻ讀・(Onishi + Space HUB)縲・
- `legacy.kbd`: 莉･蜑阪・邁｡譏鍋沿 (螟ｧ隘ｿ passthrough + F12 縺ｧ QWERTY 蛻・崛)縲ょ盾辣ｧ逕ｨ縲・

## 蜑肴署: ChgKey (Scancode Map) 縺梧怏蜉ｹ縺ｧ縺ゅｋ縺薙→

縺薙・險ｭ螳壹・ **ChgKey 縺後Ξ繧ｸ繧ｹ繝医Μ縺ｮ `Scancode Map` 縺ｧ螟ｧ隘ｿ驟榊・蛹悶＠縺溷ｾ後・
繧ｭ繝ｼ縺・kanata 縺ｫ螻翫￥** 蜑肴署縺ｧ譖ｸ縺九ｌ縺ｦ縺・ｋ (kanata 蛛ｴ縺ｧ縺ｯ螟ｧ隘ｿ螟画鋤繧偵＠縺ｪ縺・縲・

縺薙・讒矩縺ｯ螳滓ｸｬ縺ｧ遒ｺ隱肴ｸ医∩:

- 迚ｩ逅・W 繧ｭ繝ｼ謚ｼ荳区凾縲´L hook (winIOv2 繝舌ャ繧ｯ繧ｨ繝ｳ繝・ 縺瑚ｦｳ貂ｬ縺吶ｋ
  `KBDLLHOOKSTRUCT` 縺ｯ `vk=0x4C(L) scan=0x26` = **Scancode Map 驕ｩ逕ｨ蠕・*縺ｮ蛟､縲・
- 騾・↓ `SendInput` 縺ｧ豕ｨ蜈･縺励◆繧ｹ繧ｭ繝｣繝ｳ繧ｳ繝ｼ繝峨・ `Scancode Map` 繧・
  騾夐℃縺励↑縺・(scan 0x11 縺ｯ 0x11 縺ｮ縺ｾ縺ｾ隕ｳ貂ｬ)縲Ｌanata 縺ｮ蜃ｺ蜉帷ｵ瑚ｷｯ繧・
  蜷梧ｧ倥↓繝ｪ繝槭ャ繝励＆繧後↑縺・◆繧√‥eflayer 縺ｮ繧ｭ繝ｼ蜷阪′縺昴・縺ｾ縺ｾ
  繝ｬ繧､繝､繝ｼ螟画鋤 (ja-JP) 繧貞女縺代※繧｢繝励Μ縺ｸ螻翫￥縲・

kanata 縺檎函縺ｮ繧ｹ繧ｭ繝｣繝ｳ繧ｳ繝ｼ繝峨ｒ隱ｭ繧 Mac 迚医→縺ｯ讒矩縺碁・↓縺ｪ繧・
Mac 縺ｯ defsrc = 迚ｩ逅・・鄂ｮ + kanata 閾ｪ霄ｫ縺悟､ｧ隘ｿ螟画鋤繧呈球蠖薙・
Windows 縺ｯ defsrc = ChgKey 驕ｩ逕ｨ蠕後・繧ｭ繝ｼ蜷・+ 螟ｧ隘ｿ螟画鋤縺ｯ ChgKey 縺梧球蠖薙・

`Scancode Map` 縺檎ｩｺ (ChgKey 譛ｪ驕ｩ逕ｨ) 縺ｮ迺ｰ蠅・〒縺ｯ螟ｧ隘ｿ驟榊・縺ｫ縺ｪ繧峨↑縺・・縺ｧ豕ｨ諢上・

## 繝舌ャ繧ｯ繧ｨ繝ｳ繝・

winIOv2 繝舌う繝翫Μ (`kanata_windows_tty_winIOv2_x64.exe` / GUI 迚医ｂ蜷檎ｳｻ) 縺ｧ
菴ｿ縺・Φ螳壹Ａdeflocalkeys-winiov2` 繧剃ｽｿ縺・◆繧∵ｨ呎ｺ・LLHOOK 繝舌う繝翫Μ
(`kanata.exe`) 縺ｧ縺ｯ繝輔ぃ繧､繝ｫ閾ｪ菴薙′隱ｭ繧√↑縺・・

縺九↑繧ｭ繝ｼ (scan 0x70) 縺ｯ kanata 讓呎ｺ悶・ `kana` 蜷阪′ KEY_HANGEUL 縺ｫ隗｣豎ｺ縺輔ｌ縺ｦ
荳閾ｴ縺励↑縺・◆繧√～(deflocalkeys-winiov2 kana 241)` 縺ｧ VK_DBE_KATAKANA 蛛ｴ縺ｫ
荳頑嶌縺阪＠縺ｦ縺・ｋ縲・

### 蠢・ｦ√ヰ繝ｼ繧ｸ繝ｧ繝ｳ: v1.13.0-prerelease-1 莉･髯・

`defcfg` 縺ｮ `windows-sync-keystates none` 縺ｯ v1.13.0-prerelease-1 縺ｧ霑ｽ蜉縺輔ｌ縺溷､縺ｧ縲・
v1.12.0 莉･蜑阪〒縺ｯ荳肴ｭ｣蛟､縺ｨ縺励※隱ｭ縺ｿ霎ｼ縺ｿ繧ｨ繝ｩ繝ｼ縺ｫ縺ｪ繧・(`yes/no` 縺ｮ縺ｿ蜿礼炊)縲・

JIS 驟榊・縺ｧ縺ｯ `:` `` ` `` `@` `[` `]` `ﾂ･` 縺ｮ莉ｮ諠ｳ繧ｭ繝ｼ繧ｳ繝ｼ繝峨′ kanata 縺ｮ諠ｳ螳壹→縺壹ｌ縲・
v1.12.0 縺ｯ謚ｼ荳九・縺溘・縺ｫ縲袈nexpected keycode is pressed in kanata but not in Windows縲・
縺ｨ隱､讀懃衍縺励※迥ｶ諷九ｒ繧ｯ繝ｪ繧｢縺吶ｋ縲ゅ◎縺ｮ邨先棡縲∝酔縺倥く繝ｼ縺ｮ騾｣謇薙′關ｽ縺｡縲；UI 迚医〒縺ｯ縺ｻ縺ｼ豈主・蜉帙〒
繧ｨ繝ｩ繝ｼ騾夂衍縺悟・繧・(upstream: jtroo/kanata#2115 / #2213)縲Ｗ1.12.0 縺ｮ
`windows-sync-keystates no` 縺ｯ縺薙・繝√ぉ繝・け繧呈ｭ｢繧√ｉ繧後↑縺・Ａnone` 縺ｧ辟｡蜉ｹ蛹悶☆繧九・

豁｣蠑冗沿 v1.13 莉･髯阪′蜃ｺ縺溘ｉ縺昴■繧峨ｒ菴ｿ縺・・

## JIS 驟榊・蟇ｾ蠢・(險伜捷縺ｮ蜃ｺ蜉帛､画鋤)

kanata 縺ｮ蜃ｺ蜉帙・ ja-JP 繝ｬ繧､繝､繝ｼ縺ｧ螟画鋤縺輔ｌ繧九◆繧√√Ξ繧､繝､繝ｼ縺九ｉ emit 縺吶ｋ
繧ｭ繝ｼ蜷阪・縲袈S 繝ｬ繧､繧｢繧ｦ繝医〒諢丞峙縺励◆譁・ｭ励阪〒縺ｯ縺ｪ縺・
縲繰IS 縺ｧ縺昴・譁・ｭ励ｒ蜃ｺ縺吶せ繧ｭ繝｣繝ｳ繧ｳ繝ｼ繝峨阪ｒ菴ｿ縺・・

| 諢丞峙 | emit | 諢丞峙 | emit |
| ---- | ---- | ---- | ---- |
| `(` | `S-8` | `)` | `S-9` |
| `[` | `]` | `]` | `\` |
| `{` | `S-]` | `}` | `S-\` |
| `@` | `[` | `^` | `=` |
| `~` | `S-=` | `` ` `` | `S-[` |
| `:` | `'` | `;` | `;` |
| `"` | `S-2` | `'` | `S-7` |
| `\` | `ﾂ･` | `\|` | `S-ﾂ･` |
| `_` | `S-ro` | `=` | `S--` |
| `+` | `S-;` | `*` | `S-'` |
| `<` | `S-,` | `>` | `S-.` |
| `?` | `S-/` | `-` | `-` |

豕ｨ諢・ 蜷榊燕 `yen` 縺ｯ 0x2B (US 縺ｮ `\` 菴咲ｽｮ) 縺ｮ蛻･繧ｭ繝ｼ縲Ａﾂ･` (0x7D) 繧剃ｽｿ縺・・

## 繝ｬ繧､繝､繝ｼ讎りｦ・

- BASE: F1 = Onishi <-> QWERTY 蛻・崛 (ChgKey 縺ｧ F1竍Гaps 貂医∩)縲・
  Caps 謚ｼ縺嶺ｸｭ = extra (謨ｰ蟄礼乢繝ｻ遏｢蜊ｰ)縲ヾpace tap = Space / hold = HUB縲・
- HUB (Space 謚ｼ縺嶺ｸｭ): HJKL 遏｢蜊ｰ縲＿ 讀懃ｴ｢ (Ctrl+F)縲〆UIOP 陦碁ｭ/隱・譁・ｭ/隱・陦梧忰縲・
  [ ] 蜑・谺｡繧ｿ繝・(證ｫ螳・縲｀ 繝槭え繧ｹ繝｢繝ｼ繝峨・
  LShift tap = 蜊願ｧ・蜈ｨ隗偵・hold = 蟾ｦ繧ｷ繝ｳ繝懊Ν+蜿ｳ繝・Φ繧ｭ繝ｼ縲・
  RShift tap = 縺九↑繝ｻhold = 蜿ｳ繝・Φ繧ｭ繝ｼ+蟾ｦ繧ｷ繝ｳ繝懊Ν縲・
  騾・・ Shift 繧ｿ繝・・ = Automation 繝ｬ繧､繝､繝ｼ (one-shot)縲・
- MOUSE: WASD/HJKL 遘ｻ蜍輔ヾhift 邊ｾ蟇・、lt 鬮倬溘ヾpace/Esc 謌ｻ繧九・

Mac 迚医°繧峨・荳ｻ縺ｪ蟾ｮ蛻・

- 繝輔ぃ繧､繝ｫ髢薙・繧ｭ繝ｼ繧ｳ繝槭Φ繝・ `M-*` 竊・`C-*` 邉ｻ (redo = C-y縲∥pp 蛻・崛 = A-tab 遲・縲・
- 繧ｹ繧ｯ繝ｪ繝ｼ繝ｳ繧ｷ繝ｧ繝・ヨ: `M-S-s` (鬆伜沺) / `prnt` (蜈ｨ逕ｻ髱｢) / `A-prnt` (繧｢繧ｯ繝・ぅ繝也ｪ・縲・
- IME 蛻・崛 tap: Mac 縺ｮ `eisu` 竊・蜊願ｧ・蜈ｨ隗・(`grv`)縲～kana` 縺ｯ縺昴・縺ｾ縺ｾ (0x70)縲・
- Home/End/譁・ｭ譁・忰: Mac 縺ｮ Cmd 邉ｻ 竊・Windows 縺ｮ Ctrl/Home/End 邉ｻ縲・

## 讀懆ｨｼ繝ｻ襍ｷ蜍・

```powershell
# 讒区枚繝√ぉ繝・け (v1.13.0-prerelease-1 莉･髯阪・ winIOv2)
kanata_windows_tty_winIOv2_x64.exe --check --cfg win\kanata-jis.kbd

# 襍ｷ蜍・
kanata_windows_tty_winIOv2_x64.exe --cfg win\kanata-jis.kbd

# 邱頑･邨ゆｺ・ LCtrl + Space + Esc 蜷梧凾謚ｼ縺・
```

## 譌｢遏･縺ｮ譛ｪ讀懆ｨｼ轤ｹ

- 繝ｬ繧､繝､繝ｼ蜀・・ `C-S-tab` / `C-tab` (蜑・谺｡繧ｿ繝・ 縺ｯ證ｫ螳壹・
- 螳滓ｩ溘〒縺ｮ騾夐崕繝・せ繝・(縺九↑ tap縲√ユ繝ｳ繧ｭ繝ｼ縲√・繧ｦ繧ｹ繝｢繝ｼ繝・ 縺ｯ
  `--check` 縺ｾ縺ｧ縺ｯ遒ｺ隱肴ｸ医∩縲ょ虚菴應ｸ蠑上・遒ｺ隱阪・縺薙ｌ縺九ｉ縲・
