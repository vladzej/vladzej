
<p align="center">
  <img alt="DIVIDER" src="https://github.com/user-attachments/assets/a5dc0f06-35d3-429d-8fe5-2f5a61581f9e" />
</p>

<br /><br />

<table>
  <tr>
    <td align="center" width="50%">
      <img alt="GRAPHIC (2)" width="85%" src="https://github.com/user-attachments/assets/1c90e021-13c2-4410-9025-2fcbbae27401" />
      <br /><br />
      <p align="center">
        <a href="https://vladzej.straw.page"><img alt="badge1" src="https://img.shields.io/badge/STRAWPAGE-000000?style=flat-square" /></a>
        <a href="https://colormytree.me/2026/01M96WV88ZESF5R5PHWE1S2QSG"><img alt="badge2" src="https://img.shields.io/badge/SIGN MY TREE-000000?style=flat-square" /></a>
        <a href="https://pronouns.cc/@kvifed"><img alt="badge3" src="https://img.shields.io/badge/PRONOUNS-000000?style=flat-square" /></a>
        <a href="https://guns.lol/kvifed"><img alt="badge4" src="https://img.shields.io/badge/GUNS-000000?style=flat-square" /></a> 
        <a href="https://vladzej.atabook.org"><img alt="badge5" src="https://img.shields.io/badge/ATABOOK-000000?style=flat-square" /></a> </p>
    </td>
    <td align="center" width="50%">
      <img alt="TEXT" width="90%" src="https://github.com/user-attachments/assets/82e73789-7970-4662-b339-ead6b8c33ac7" />
      <br /><br />
      <p>
      <p align="center">
        $\color{#6e6e6e}\textsf{ ྀི ͡◞  . 𝒹ni 𝔪𝔞𝔨𝔞𝔯𝔬𝔳}$ $\color{#bfbfbf}\textsf{𝓎umes, 𝓈hippers, 𝒾rls, 𝓀ins ‿ノ ˙}$<br />
          <p>
          <p align="center">
          $\color{#bfbfbf}\textsf{ઇ   𝓂akarov¹    𓂅}$ $\color{#6e6e6e}\textsf{𝓀vifed²  ᵎᵎ ⬚   .  𐑞}$<br />
          </p>
      <p>
        <p align="center">
        $\color{#6e6e6e}\textsf{꒡ ͝‎  𝒽e¹}$ $\color{#bfbfbf}\textsf{𝒾t²}$ $\color{#6e6e6e}\textsf{ 𝒶ny³   ͝‎ ꒡}$<br />
      </p>
      <p>
        <p align="center">
        $\color{#bfbfbf}\textsf{“𝔶𝔬𝔲𝔯 𝔢𝔵𝔦𝔰𝔱𝔢𝔫𝔠𝔢}$ $\color{#6e6e6e}\textsf{𝔴𝔞𝔰}$ $\color{#bfbfbf}\textsf{𝔞 𝔠𝔯𝔦𝔪𝔢.}$<br />
      </p>
      <p>
       <p align="center">
      $\color{#bfbfbf}\textsf{𝔩𝔦𝔣𝔢}$ $\color{#6e6e6e}\textsf{𝔦𝔰 𝔶𝔬𝔲𝔯}$ $\color{#bfbfbf}\textsf{𝔭𝔲𝔫𝔦𝔰𝔥𝔪𝔢𝔫𝔱.”}$
      </p>
        </sub>
      </p>
    </td>
  </tr>
</table>
  ‌
<div align="center">
  <table>
    <tr>
      <td align="center">
        $\color{#6e6e6e}\textsf{𝓉he}$ $\color{#bfbfbf}\textsf{𝓂akarov}$<br />
        $\color{#bfbfbf}\textsf{𝑜f}$ $\color{#6e6e6e}\textsf{𝓅onytown !}$<br />
        $\color{#bfbfbf}\textsf{〔◡◡}$ <a href="https://github.com/pt-everypony">@pt-everypony</a> $\color{#bfbfbf}\textsf{‿ノ ˙}$<br />
        $\color{#bfbfbf}\textsf{〔◡◡}$ <a href="https://github.com/PT-OF-CHRISTMAS">@pt-of-christmas</a> $\color{#bfbfbf}\textsf{‿ノ ˙}$<br />
        $\color{#bfbfbf}\textsf{〔◡◡}$ <a href="https://github.com/PonyTown-collective">@ponytown-collective</a> $\color{#bfbfbf}\textsf{‿ノ ˙}$<br />
        $\color{#bfbfbf}\textsf{〔◡◡}$ <a href="https://github.com/THE-TEMPIST">@the-tempist</a> $\color{#bfbfbf}\textsf{‿ノ ˙}$<br />
      </td>
      <td align="center">
        <a href="YOUR_LINK_HERE">
          <img width="200" alt="makarov" src="https://github.com/user-attachments/assets/3cfaeb3b-9f8f-4a3e-a640-9c27323f19f3" />
        </a>
        <br /><br />
        <details>
  <summary>$\color{#6e6e6e}\text{github's ive made}$</summary>
  <br />

  <a href="https://github.com/soapgaz">@soapgaz</a>
<a href="https://github.com/comfyclothess">@comfyslothess</a>
</details>
      </td>
    </tr>
  </table>
</div>



def strip_edge_grey(input_path: str, output_path: str, tolerance: int = 12) -> None:
    im = Image.open(input_path)
    first_rgba = im.convert("RGBA")
    w, h = first_rgba.size

  bg_colors = list({
        first_rgba.getpixel((0, 0))[:3],
        first_rgba.getpixel((w - 1, 0))[:3],
        first_rgba.getpixel((0, h - 1))[:3],
        first_rgba.getpixel((w - 1, h - 1))[:3],
    })

  def near_bg(rgb: tuple[int, int, int]) -> bool:
        return any(
            abs(rgb[0] - c[0]) <= tolerance
            and abs(rgb[1] - c[1]) <= tolerance
            and abs(rgb[2] - c[2]) <= tolerance
            for c in bg_colors
        )

  frames = []
    durations = []

   for frame in ImageSequence.Iterator(im):
        rgba = frame.convert("RGBA")
        fw, fh = rgba.size
        px = rgba.load()

  visited = set()
        stack = [(x, 0) for x in range(fw)] + [(x, fh - 1) for x in range(fw)] + [
            (0, y) for y in range(fh)
        ] + [(fw - 1, y) for y in range(fh)]

   while stack:
            x, y = stack.pop()
            if (x, y) in visited or not (0 <= x < fw and 0 <= y < fh):
                continue
            visited.add((x, y))
            r, g, b, a = px[x, y]
            if a == 0 or near_bg((r, g, b)):
                px[x, y] = (0, 0, 0, 0)
                stack.extend([(x + 1, y), (x - 1, y), (x, y + 1), (x, y - 1)])

  alpha = rgba.getchannel("A")
        p_frame = rgba.convert("RGB").quantize(colors=255, method=Image.Quantize.FASTOCTREE)
        p_frame = p_frame.point(lambda idx: idx if idx < 255 else 254)
        mask = Image.eval(alpha, lambda a: 255 if a <= 128 else 0)
        p_frame.paste(255, mask)

   frames.append(p_frame)
        durations.append(frame.info.get("duration", 100))

frames[0].save(
        output_path,
        save_all=True,
        append_images=frames[1:],
        duration=durations,
        loop=im.info.get("loop", 0),
        transparency=255,
        disposal=2,
    )

strip_edge_grey("dance.gif", "dance_clean.gif", tolerance=12)
strip_edge_grey("sneeze.gif", "sneeze_clean.gif", tolerance=12)
<p align="center">
$\color{#bfbfbf}\textsf{my maka's dont hurt them plspls}$
</p>
