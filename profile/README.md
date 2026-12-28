# e Language (IEEE 1647) Tools & Docs

<picture>
  <source type="image/svg+xml" srcset="https://raw.githubusercontent.com/e1647/.github/HEAD/profile/logo/e1647-logo.svg">
  <img src="https://raw.githubusercontent.com/e1647/.github/HEAD/profile/logo/e1647-logo.png" alt="e1647 logo: a white letter e with three colored layers behind it" width="120" align="right">
</picture>

*e* is a [hardware verification language](https://en.wikipedia.org/wiki/E_(verification_language)), standardized as [IEEE 1647](https://standards.ieee.org/ieee/1647/7193/) and used in [Cadence Specman](https://www.cadence.com/en_US/home/tools/system-design-and-verification/simulation-and-testbench-verification/incisive-specman-elite-testbench.html). It combines aspect-oriented programming, constrained random generation and functional coverage in one language.

This organization collects open-source tools, libraries and documentation for it.

## What *e* looks like

```
<'
type packet_kind_t: [SHORT, LONG];

struct packet_s {
    kind: packet_kind_t;
    data: list of byte;
    keep data.size() in [1..1500];
};

extend SHORT packet_s {
    keep data.size() <= 64;
};
'>
```

## Learn more

- [*e* on Wikipedia](https://en.wikipedia.org/wiki/E_(verification_language)): overview and history of the language
- [IEEE 1647-2019](https://standards.ieee.org/ieee/1647/7193/): the current edition of the standard
- [Specman Elite](https://www.cadence.com/en_US/home/tools/system-design-and-verification/simulation-and-testbench-verification/incisive-specman-elite-testbench.html): Cadence's product page

## Disclaimer

This is an independent, unofficial project. It is not affiliated with or endorsed by Cadence Design Systems, IEEE or Accellera. Specman is a trademark of Cadence Design Systems, Inc. All other trademarks belong to their respective owners.

Mirrored code remains under its original license and copyright.
