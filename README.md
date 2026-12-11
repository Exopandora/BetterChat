# BetterChat #
BetterChat is an unofficial addon for TeamSpeak 6 and aims to provide a better chat experience for the TeamSpeak 6 client.
It enables support for BBCodes, improving messages sent by TeamSpeak 3 users, and automatic rich embeds for any website, including dedicated embeds for video, audio, image and twitter content.
It works in both compact and detailed view.

## BBCode support ##  
BetterChat readds support for BBCodes in chat, just like in TeamSpeak 3.
Currently, the following tags are supported:

> [!NOTE]
> For BetterChat 5.0.0 and later, Markdown and BBCode syntax can no longer be mixed.
> When a message contains any BBTag, all Markdown formatting will be ignored.

### Common ###
| Code      | Syntax                                                                            | Example                                    |
|-----------|-----------------------------------------------------------------------------------|--------------------------------------------|
| bold      | [b]bold[/b]                                                                       | ![bold](images/bbcodes/bold.png)           |
| color     | [color=#FFA500]hexcode[/color] or [color=orange]css color[/color]                 | ![color](images/bbcodes/color.png)         |
| highlight | [highlight]highlighted text[/highlight]                                           | ![highlight](images/bbcodes/highlight.png) |
| italic    | [i]italic[/i]                                                                     | ![italic](images/bbcodes/italic.png)       |
| strike    | [s]strike[/s]                                                                     | ![strike](images/bbcodes/strike.png)       |
| underline | [u]underline[/u]                                                                  | ![underline](images/bbcodes/underline.png) |
| url       | [url]ht<span>tps://example.com[/url] or [url=ht<span>tps://example.com]text[/url] | ![url](images/bbcodes/url.png)             |

### Lists and Tables ###
| Code  | Syntax                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Example                                                                                                                             |
|-------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| list  | [list]<br/>&nbsp;&nbsp;[li]first item[/li]<br/>&nbsp;&nbsp;[li]second item[/li]<br/>[/list]<br/><br/>List tags optionally support setting the list item style type:<br/><ul><li>Unordered lists: "disc", "circle", "square"</li><li>Ordered lists: "1", "i", "I", "a", "A"</li></ul>Example:<br/><br/>[list=square]<br/>&nbsp;&nbsp;[li]first item[/li]<br/>&nbsp;&nbsp;[li]second item[/li]<br/>[/list]<br/><br/>List items can be turned into task items by setting their tag value to either "o" for unckecked or "x" for checked task items. Example:<br/><br/>[list]<br/>&nbsp;&nbsp;[li=x]checked item[/li]<br/>&nbsp;&nbsp;[li=o]unchecked item[/li]<br/>[/list] | ![list](images/bbcodes/unordered_list.png)<br/>![styled list](images/bbcodes/list.png)<br/>![tasklist](images/bbcodes/tasklist.png) |
| ol    | [ol]<br/>&nbsp;&nbsp;[li]first item[/li]<br/>&nbsp;&nbsp;[li]second item[/li]<br/>[/ol]                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | ![ol](images/bbcodes/ordered_list.png)                                                                                              |
| table | [table]<br/>&nbsp;&nbsp;[tr]<br/>&nbsp;&nbsp;&nbsp;&nbsp;[th]first header[/th]<br/>&nbsp;&nbsp;&nbsp;&nbsp;[th]second header[/th]<br/>&nbsp;&nbsp;[/tr]<br/>&nbsp;&nbsp;[tr]<br/>&nbsp;&nbsp;&nbsp;&nbsp;[td]first value[/td]<br/>&nbsp;&nbsp;&nbsp;&nbsp;[td]second value[/td]<br/>&nbsp;&nbsp;[/tr]<br/>[/table]                                                                                                                                                                                                                                                                                                                                                      | ![table](images/bbcodes/table.png)                                                                                                  |
| ul    | [ul]<br/>&nbsp;&nbsp;[li]first item[/li]<br/>&nbsp;&nbsp;[li]second item[/li]<br/>[/ul]                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | ![ul](images/bbcodes/unordered_list.png)                                                                                            |

### Quotes and Callouts ###
| Code      | Syntax                                                           | Example                                    |
|-----------|------------------------------------------------------------------|--------------------------------------------|
| caution   | [caution]caution[/caution]                                       | ![caution](images/bbcodes/caution.png)     |
| important | [important]important[/important]                                 | ![important](images/bbcodes/important.png) |
| note      | [note]note[/note]                                                | ![note](images/bbcodes/note.png)           |
| quote     | [quote]quoted text[/quote] or [quote="title"]quoted text[/quote] | ![quote](images/bbcodes/quote.png)         |
| tip       | [tip]tip[/tip]                                                   | ![tip](images/bbcodes/tip.png)             |
| warning   | [warning]warning[/warning]                                       | ![warning](images/bbcodes/warning.png)     |

### Code and Math ###
| Code        | Syntax                                 | Example                                        |
|-------------|----------------------------------------|------------------------------------------------|
| code        | [code]text[/code]                      | ![code](images/bbcodes/code.png)               |
| latex       | [latex]2+2=4[/latex]                   | ![latex](images/bbcodes/latex.png)             |
| math or tex | [math]2+2=4[/math] or [tex]2+2=4[/tex] | ![math](images/bbcodes/math.png)               |
| pre         | [pre]inline code[/pre]                 | ![pre](images/bbcodes/pre.png)                 |
| subscript   | [sub]subscript[/sub]                   | ![subscript](images/bbcodes/subscript.png)     |
| superscript | [sup]superscript[/sup]                 | ![superscript](images/bbcodes/superscript.png) |

### Reveal ###
| Code    | Syntax                                                                           | Example                                                                                                                 |
|---------|----------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|
| details | [details]collapsed text[/details] or [details="summary"]collapsed text[/details] | ![collapsed details](images/bbcodes/details_collapsed.png)<br/>![expanded details](images/bbcodes/details_expanded.png) |
| spoiler | [spoiler]spoiler[/spoiler]                                                       | ![spoiler](images/bbcodes/spoiler.png)                                                                                  |

### Heading ###
| Code | Syntax             | Example                                  |
|------|--------------------|------------------------------------------|
| h1   | [h1]heading 1[/h1] | ![heading1](images/bbcodes/heading1.png) |
| h2   | [h2]heading 2[/h2] | ![heading2](images/bbcodes/heading2.png) |
| h3   | [h3]heading 3[/h3] | ![heading3](images/bbcodes/heading3.png) |
| h4   | [h4]heading 4[/h4] | ![heading4](images/bbcodes/heading4.png) |
| h5   | [h5]heading 5[/h5] | ![heading5](images/bbcodes/heading5.png) |
| h6   | [h6]heading 6[/h6] | ![heading6](images/bbcodes/heading6.png) |

### Alignment ###
| Code    | Syntax                            | Example                                |
|---------|-----------------------------------|----------------------------------------|
| center  | [center]centered text[/center]    | ![center](images/bbcodes/center.png)   |
| justify | [justify]justified text[/justify] | ![justify](images/bbcodes/justify.png) |
| left    | [left]left aligned text[/left]    | ![left](images/bbcodes/left.png)       |
| right   | [right]right aligned text[/right] | ![right](images/bbcodes/right.png)     |

### Others ###
| Code           | Syntax                                                                                                                                                                                                                                                            | Example                                  |
|----------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------|
| footnote or fn | text[footnote]footnote[/footnote]                                                                                                                                                                                                                                 | ![footnote](images/bbcodes/footnote.png) |
| hr             | first paragraph[hr]second paragraph                                                                                                                                                                                                                               | ![hr](images/bbcodes/thematic_break.png) |
| mermaid or mmd | [mermaid]<br/>sequenceDiagram<br/>&nbsp;&nbsp;Alice->>+John: Hello John, how are you?<br/>&nbsp;&nbsp;Alice->>+John: John, can you hear me?<br/>&nbsp;&nbsp;John-->>-Alice: Hi Alice, I can hear you<br/>&nbsp;&nbsp;John-->>-Alice: I feel great!<br/>[/mermaid] | ![mermaid](images/bbcodes/mermaid.png)   |

Tag values can optionally be surrounded by double-quotes in order to include closing square bracket characters. The double-quotes themselves can be escaped using a backslash. Example: `[details="A quoted tag value including a \" and a ] character"]`.

## Rich Embeds ##
BetterChat supports automatic rich embeds for any website, including dedicated embeds for video, audio, image and twitter content.
Due to technical limitations, not all video and audio formats are supported at the moment.

> [!IMPORTANT]
> As of BetterChat version 6.0.0, rich embeds are no longer supported.

### Video Embed ###
![Video Embed](images/embeds/video.png)

### Audio Embed ###
![Audio Embed](images/embeds/audio.png)

### Twitter Embed ###
![Twitter Embed](images/embeds/twitter.png)

### Generic Embed ###
![Generic Embed](images/embeds/generic.png)

## Styling ##
Custom styling for the image preview can be changed in the `static/betterchat/style.css`.
Rich embeds use the already existing CSS classes of the TeamSpeak client and should be compatible with already existing themes.

## Installation ##
> [!NOTE]
> * Depending on your installation directory you may need elevated permission privileges
> * The installation process needs to be repeated after each TeamSpeak update
> * Please check the [compatibility](https://github.com/Exopandora/BetterChat#compatibility) section before installing BetterChat
> * Installation for TeamSpeak 5 requires the [TS5AddonInstaller](https://github.com/FelixVolo/TS5AddonInstaller/releases)

### Installer ###
Installation steps:
1. Download the TS6AddonInstaller for your operating system from [here](https://github.com/Exopandora/TS6AddonInstaller/releases)
2. Start the installer
3. Select your TeamSpeak installation directory
4. Select "BetterChat"
5. Click on "Install"

## Configuration ##
BetterChat can be enabled and disabled while TeamSpeak is running.
Simply navigate to the Chats category of the TeamSpeak settings.
There you can toggle individual features, like BBCode support or Rich Embeds, or enable and disable the addon entirely.

![BetterChat Settings](images/settings.png)

## Building from source ##

### Requirements ###
1. A recent Node.js installation

### Compiling ###
Clone the repository and run the following commands in the root directory of this repository:
```shell
npm install
npm run build
```
The resulting archive can be found in the `build/dist` directory.

## Compatibility ##

| TeamSpeak 6 | Windows       | Linux         | MacOS         |
|-------------|---------------|---------------|---------------|
| Beta 5.3    | 6.1.0+        | 6.1.0+        | 6.1.0+        |
| Beta 5.2    | 6.0.0+        | 6.0.0+        | 6.0.0+        |
| Beta 5.1    | 5.3.0+        | 5.3.0+        | 5.3.0+        |
| Beta 5      | 5.2.0+        | 5.2.0+        | 5.2.0+        |
| Beta 4.1    | 5.1.0-5.1.1   | 5.1.0-5.1.1   | 5.1.0-5.1.1   |
| Beta 4      | 5.0.0+        | 5.0.0+        | 5.0.0+        |
| Beta 3.4    | 3.4.0 - 4.1.0 | 3.4.0 - 4.1.0 | 3.4.0 - 4.1.0 |
| Beta 3.3    | -             | -             | -             |
| Beta 3.2    | 3.3.0 - 3.4.0 | 3.3.0 - 3.4.0 | 3.3.0 - 3.4.0 |
| Beta 3.1    | 3.2.0 - 3.4.0 | 3.2.0 - 3.4.0 | 3.2.0 - 3.4.0 |
| Beta 3      | 3.1.0 - 3.4.0 | 3.1.0 - 3.4.0 | 3.1.0 - 3.4.0 |
| Beta 2      | 3.0.0 - 3.4.0 | 3.0.0 - 3.4.0 | 3.0.0 - 3.4.0 |

<details>
<summary>TeamSpeak 5</summary>

| TeamSpeak 5 | Windows       | Linux         | MacOS         |
|-------------|---------------|---------------|---------------|
| Beta 77     | 2.5.0 - 2.6.1 | 2.5.0 - 2.6.1 | 2.5.0 - 2.6.1 |
| Beta 76     | 2.4.0+        | 2.4.0+        | 2.4.0+        |
| Beta 75     | 2.3.0+        | 2.3.0+        | 2.3.0+        |
| Beta 74     | 2.1.0 - 2.2.1 | 2.1.0 - 2.2.1 | 2.1.0 - 2.2.1 |
| Beta 73     | 1.2.0 - 2.2.1 | 1.2.0 - 2.2.1 | 1.2.0 - 2.2.1 |
| Beta 72     | 1.1.0 - 2.2.1 | 1.1.0 - 2.2.1 | n/a           |
| Beta 71     | -             | -             | n/a           |
| Beta 70     | 1.0.0 - 1.0.4 | 1.0.0 - 1.0.4 | 1.0.0 - 1.0.4 |

</details>
