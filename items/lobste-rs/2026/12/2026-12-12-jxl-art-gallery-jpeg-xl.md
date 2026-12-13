---
title: JXL Art Gallery – JPEG XL
link: https://jpegxl.info/art/
source: lobste-rs
published: 2026-12-12T21:08:58Z
updated: 2026-12-12T21:08:58Z
first_seen: 2026-12-13T14:58:13.990724944Z
authors:
- jpegxl.info via jrwren
labels:
- art
summary: Comments
content: extracted
html: 2026-12-12-jxl-art-gallery-jpeg-xl.html
remote_preview:
  url: https://jpegxl.info/images/OG_Image-JPEG_XL-neon-tunnel-glow.webp
---

JXL art is a form of procedural image generation that exploits the powerful meta-adaptive context model (and other coding tools) of JXL to produce interesting-looking images that are tiny JXL files. [You can try it yourself here!](https://www.januschka.com/jxl-art/)

If you have made JXL Art yourself, please share it on the [JXL Discord](https://discord.gg/DqkQgDRTFu) and perhaps it will be added here!

## Recent works

[JXL art gallery with source links](https://jpegxl.info/art/big_gallery.html) — SDR pieces with links to the [JXL Art](https://www.januschka.com/jxl-art/) tool so you can view, edit, and download the “source code”. [HDR pieces](https://jpegxl.info/art/hdr.html) are on a separate page.

## History and Early Works

The JPEG XL bitstream was finalized in January 2021. It became clear (to its authors) that “interesting stuff” could be done with tiny JXL files, because of the combination of compact headers, powerful entropy coding, and the MA tree context modeling. Jon Sneyers had already [played with representing cellular automata as MA trees](https://cloudinary.com/blog/compressing_cellular_automata) in the context of [FLIF](https://flif.info/), and suggested trying something similar in JXL, noting that JXL’s MA trees are even more expressive than FLIF’s, and that unlike FLIF’s, JXL’s entropy coding can encode zero-residual-entropy pixels in literally zero bits. On March 23rd, Luca Versari wrote the `jxl_from_tree` utility, which was turned into an [online tool](https://jxl-art.lucaversari.it/) by Surma. The #jxl-art channel was started on the [JXL Discord](https://discord.gg/DqkQgDRTFu). This was the start of the JXL “art movement”. An [updated version of that tool](https://www.januschka.com/jxl-art/) is maintained today by Helmut Januschka.

[Early works by Jon from end of March and April 2021](https://jpegxl.info/art/2021-04_jon.html) feature a variety of styles and subjects, from very abstract or mathematical to organic and realistic. This first series culminated in this piece [(“source code”)](https://jxl-art.lucaversari.it/?zcode=bVRNc5swEL3zK_aclIkkDLZ76EySSZtDhnaSznBWbAU0AURAjuN_X60-QHFzQmif3r59u9KN1Hsx6AYoSX6PUvSaa6l6WCeV3JttRlab5F7IutEGwlbJ4-1fKJLrdmh48nPknfijJkiLgkFKCUmuLmA3qmEC3QiQvdQwquME_MhP34D3exj4qEG92PgkOGgFtdDAgX3PgE-D2JkjqAEurpKkVPqBTxoM7VHAUbYtqHcxtvwEk-qEbmRfg5Gr1eBI5WTPyRfYwQ9gSQpPwirPkEMN_O0g4LkGwyBGCzXbt82oOo5__hwJC4qLGpmop0pzG_wweyu7qtKqMj8pAqrwIR6dERIx-HPEISN1BhWCRe7Cl5CFjFsMG5kPh1nkCQmt20-vJ-trpw6md7KfPOI8JSr9dW-WSHv9XpeXJSbJMVBWaYkl5ITMwTsjMDd_FkUB3RMfWkSZgnu2y-fpLV9BLGGJtQZHUlctKhehGlRICc29gyRSS2O1LFbHEsvyaIpXXS-m_wvHtjg37fyKPXIHz5nP4ur-BFp5DNrhkrSqVn5klmEzVZuMeB9c91xiO2Z9ezK22BlHsJ35ZbqYdRODlteMrMdyvFVRh_NibmBBqWtGNClkG4BFtgnLDQ2TuiKhWNuEu-UTsOTTeLguMDaHGVvPBH5rTb4gP9PoE1VRoohoOR6ObRmL0-BWNrPnZNH2NQu-OKpVY3hUrKfxVV4umbX9ML4dlJwEYuYKTKBX7jXxvXhWWqtubl1A_gM) from April 23rd, 2021:

### Tropical Island Sunset with JXL logo overlay

2021, Jon Sneyers, image/jxl, 218 bytes

## Animation and Splines

More features were added to the `jxl_from_tree` utility. Jon added support for animation and blend modes in May 2021. Sami Boukortt added [support for splines](https://github.com/libjxl/libjxl/pull/247) on June 29th. With splines, smooth curves can be drawn easily, which nicely complements what can be achieved with MA trees.

![Animated JXL logo](https://jpegxl.info/images/art/anim_jxl_logo.jxl)

## JXL Art Compos

### Inércia Demoparty 2022

In November 2022, a compo was organized at the [Inércia Demoparty 2022](https://2022.inercia.pt/).

**First place:**

### Iceberg

2022, 0b5vr, image/jxl, 34 bytes

![Iceberg](https://jpegxl.info/images/art/2022-11-iceberg.jxl)

**Second place:**

### block nebula

2022, byteobserver, image/jxl, 98 bytes

![block nebula](https://jpegxl.info/images/art/2022-11-block_nebula.jxl)

**Third place:**

### JXL

2022, \_wb\_, image/jxl, 352 bytes

![JXL](https://jpegxl.info/images/art/2022-11-jxl.jxl)

### August 2021 Compo

In August 2021, a competition was held in the #jxl-art channel on the JXL Discord.

**First place:**

### Rubin golden vase 1

2021, totocaca, image/jxl, 81 bytes [(source)](https://jxl-art.lucaversari.it/?zcode=rZJJTgMxEEXXrlP4Am3V5GmDBBKIFQJlwTqiG2JEOhFxNpye6g7iAuCSbJXf9y9Pz23sOy-McD-1t133WhBgc_xo8_R03s69fW17O8zX4_v51PfT3P0vB28tIvo_xerC_-Iy1D_bkISkjoNQLS6HqEhuwJAyZqc2SFGHQS2jUEuqC2RRrjUWEkMx5YJCGheF2CRp0uLQUBLJiFwN2Sot5ok5YXHkrLQJuLDlymXhZEXI6ovRIDVWUo1Mq5OkmCNj5Likl7g4ZBQ0VNdd2yGS2APlhdhuWdBcFjFQQl8ugwkAbufx51HhpvVxOtqvIIS7z-1-ejyc7G4G0wK0V__irzzB4B_WfjN1zxHhGw)

![Rubin golden vase 1](https://jpegxl.info/images/art/2021-08_totocaca.jxl)

**Second place:**

### zou

2021, wwwwwwww, image/jxl, 740 bytes [(source)](https://jxl-art.lucaversari.it/?zcode=7Vq7jl03DOzPV5w-cCC-9GgDBEjvIj_gRbxAYLjY_0dmSK23udeNmxSCi7F0dB53SA5Jaf9-_fL29Z6tXX-9vP7z9e3u-O8fr29fXr5jXq_P3_99_fZyfbK7_cq__8ED2u_xi0_oMm4Lu7rJbT6vHkADDr1NgNNunQsot3LdwFgx3_utTbC-3zLwnPBbHNd7u0Ux3-MWcawftzTgwjzM0NdMHG0B7RqC-9oEcv0ey8B1wfP2-njHDsR9XXBdgR3rMT-BivvXAk58XwDxvb3lehPF9zt-F75rEMfVHb8z9Prz25ftDscrPp7gamAJGEAdV4BV034FrGwKb2j0FrBqYLfTa-Aty9IbHNbrEbeTbcy7E9vtgfsc1we8wTGe9Dq9g14Ba0XDdcGY1moTaHjfyHHAK0PaFY5xw_e4533hE88hrts753u-NxzvhxdwnSvu5_tkXQEvd3h1NMnv9DVy7KvndV-8r9W87_Hqx0see8lmxxesvMDigNUQ67A0MICR48PeQ_Y2O46YcsSOB3zZNmpslMPeE_aKHfdRkYt8wIi2wfGJ2MdPeGfHRvmazZY6lzhmzc9e6ybZjMIuhdT1GUD47HSg4T7Og33b16GnhX1jbMR6mzlW6i10VvtKPNZ69IR3drSXr2snaw5klppAz-ya88iuibBezsNamlbjulZIKyW2up7ZE9bIrIz3ZNYcxxqPrYFawgZYdtQ6zjFro9h4KsknrLH-JksL7HUFgq0BH2U9jppBh6QyaKys1NIX4YOyZiqKsLKzuNBTpKJIC9wn12SbgjIfI9SDCBAdKwG9Ah4Jo_CaopPBixRStwh64XMIfIyaX4KCU2FMEd6K16D9wCfjdS0LXGGBOzDPwhdtkIyO1yN02ihEAWsZUvx5I0PQ3DNkWTAfp3iYhjqbyVWIZo7pwZgmumVTxjRkaBNskV1Fco9CNqtIN3CQbDvcPNfDQTIEnc0fC1Hh8zlut6KNcAgbm0YPNpVaYxYPaAeEhSqsvvB6OMfC2-EqBLjYwjf0alSNjS0LDDa8TJ34ZvEjlk8svNlBqw22wKJwW2Bk4hfEBeUgcdASK-MHsZYiK454QsMmpz1_moqKHYU6JWtmYNEuhf9DyS4VzItARFf6t8zyc8QA5oG8P9VNMy4KV82jFeG6VEdu8qAwEMZlg_h2z20BYXyibJQJdYyJ9zBu8R2tbYQKBqwtlutUcR_Em6gILWVcotw81n1o3c1OIdlDjkLKy1wjVaYZy8DcjGHOqU0aHVbzKOaJRrWkUulGg1VQNqJ4SbU0pFomTxbvipRMheOW2bs6H-s8bDylNiadiobi21EJiHsmD25QMnsIKgHmLlkcI4YQoxxrVIOqzCujysbMdbw-LSsHm7CW8z5L9NxqQ45qHFvlQr6fMcYtulYlkDd4Q6t5xXc4KxvEHHMg4rQwZuZQfq9zw9U_fs-x9sM8xm3kQIXCujBgnTY3WpaaqDZQP5489az4L3Z0wedZFWcMtCz-WW1D3ZJNqE-yTAWDuh02H_uiWB7BINqh09DxxvwwimXmCypNom8sXdfJ9Vg3e1bFh92Hvko9ZC0F3RRjh8dxz5qGKKxcrWod6r5Ar4UdI3wYXSHmwTb0V-jraGjZwLL9FLI-WCtF6n7WTKzF8LzM5o1ZXapmwnx2lq3GPHjTtDbHsCprPOYddpzMOz02SiFrLh6s-TueWHpWY4HNxtoK7KK7g6WQrcGirzxORJwBwS77GGLfYyhUruOxaDux9ITdzU7qOfuRzkNjssrD2ZHs8hBZXWre6tCWfYxyE8jYt4_sZ1TOEchP8kFjbbLSJ7m5jk6vdigGd1c4tqw4oUZZcariOvfH9CjDsyOSYsdGS9-0rumz5uWjpj19k90VtHhbIX5Y47D6eMeCLK4d8ZKb5syWpbcrjyRk76OW7o6tu1Lz1N9VOkyWCzWv0wqpLFSMGKU40fe4_kwl9Xy1PAKp98h-L5A7Epznfi7Geo6sn1lxs0O2CmmFWSi6cV-XVahtY9-6L5lVaaXD8mOWY_vw-MBksW_2pLKo951FK7YOmw_13KgEkcg_EOPul_AoO5VH8ihbJnesxx6vypqdiuC1K9Z4pF21iKWPIy-4p1UsFY3vWcenf2KFYqewpxV4MmMeqRy0RmZTstzKCiebPj9dKXbKN2vHNvcaEy1ZTF_f2Y8-Tr1O3-VZ1s56ltlQajxpBavn0Ke5M0xloVXo6_R9Kk7irJhgDGVMVfdkPjZqzae1_UcMfljz0_355e3-7bbrPw)

![zou](https://jpegxl.info/images/art/2021-08_wwwwwwww.jxl)

**Third place:**

### Lucifer's Dominion: Synthesis

or, popularly, “Jon's are more titillating” — 2021, monad, image/jxl, 73 bytes [(source)](https://jxl-art.lucaversari.it/?zcode=lZGxboMwEIZ3P8WJJUNiCbeiAwNL2qWqGJpKzJQ4iSXHjsCRytv3bGNj2g70BpS7fHf332-A1fG-_wD2QNbi4gQjVJCT9fzXP3jEa6hWwjniq9C6ob-mUmaXJQytX1ConUoTsuHifDH8CNtQYXk-dXbIM0LhwA1QeHrED0zJhBZhh59OXKdr88wMsyKPba5KCsvE9S62Ybk7yEeV2BBvSE_062LNTicxKVhqyUJ8EEUWNszhxfx4OxQQzausgOWfdaLOy4t04y6JcOdSryjuK8hSavjtrP_LqsW1mOGDJL7745NRdHqGtMmPByOM5KWvZG_3Tpx4vxkwedZXoYRWpes4jMpc-CCGDED3u_nYm77dZdvLcRcmZ69abYa4p-05XHXPQwEXWuuFlK0R6py5-udYIqTa4zc)

![Lucifer's Dominion: Synthesis](https://jpegxl.info/images/art/2021-08_monad.jxl)
