Alynx's RIME configurations.
============================

# Usage

This is based on Luna Pinyin and Aurora Pinyin, and uses emoji and zhwiki dictionaries.

On Arch Linux you need to install `rime-luna-pinyin` from official repo and `rime-aurora-pinyin-git` or `rime-aurora-pinyin` (This one is not frequently updated so I packaged the `-git` one) from AUR. It also depends on `rime-emoji` for emoji (only use it's opencc dict, I have a custom patch) and `rime-pinyin-zhwiki` for extended dictionary. If you are Arch Linux users, just run those commands to install them all (thanks to felixonmars):

```
# pacman -S librime ibus-rime rime-luna-pinyin rime-emoji rime-pinyin-zhwiki
$ paru rime-aurora-pinyin-git
```

On macOS, you need to manually download the following files from their GitHub repo, because they are too big to include in this repo:

- From <https://github.com/hosxy/rime-aurora-pinyin/>:

```
aurora_pinyin.dict.yaml
aurora_pinyin.schema.yaml
```

- From <https://github.com/felixonmars/fcitx5-pinyin-zhwiki/>:

```
zhwiki.dict.yaml
zhwikisource.dict.yaml
```

- From <https://github.com/rime/rime-emoji>:

```
emoji_suggestion.yaml
opencc/emoji_category.txt
opencc/emoji_word.txt
opencc/emoji.json
```

About emoji related stories, see <https://github.com/rime/rime-emoji/blob/master/README.md#%E8%87%AA%E5%8A%A9%E5%AE%89%E8%A3%9D>, <https://github.com/rime/rime-emoji/issues/16> and <https://github.com/hosxy/rime-aurora-pinyin/issues/13>.

The reason why I don't use `plum` is because it runs scripts to install itself and modifys my shell configurations directly.

Then click deploy button in menu to trigger RIME's deploy. `ibus restart` or `ibus-daemon -rdx` could also work for ibus-rime.

For detailed features in Chinese please go to my blog article: <https://sh.alynx.one/posts/My-RIME/>.
