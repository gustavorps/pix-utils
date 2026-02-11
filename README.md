<p align="center"><img alt="pix-utils" src="./examples/example-react/public/logo-pix.png" width="128px" /></p>

# <p align="center">Pix-Utils<p>

<p align="center">
  <a
    href="https://github.com/thalesog/pix-utils/blob/master/LICENSE"
    target="blank"
  >
    <img
      src="https://img.shields.io/github/license/thalesog/pix-utils?style=for-the-badge&color=blueviolet"
      alt="License"
    />
  </a>
  <a href="https://github.com/thalesog/pix-utils/stargazers" target="blank">
    <img
      src="https://img.shields.io/github/stars/thalesog/pix-utils?style=for-the-badge&color=blueviolet"
      alt="Stars"
    />
  </a>
  <br />
  <a href="https://www.npmjs.com/package/pix-utils" target="_blank">
    <img
      src="https://img.shields.io/npm/v/pix-utils.svg?style=for-the-badge&color=blueviolet&logo=npm"
      alt="Version"
    />
  </a>
  <a
    href="https://github.com/thalesog/pix-utils/actions/workflows/release.yaml"
  >
    <img
      src="https://img.shields.io/github/workflow/status/thalesog/pix-utils/Release?style=for-the-badge&color=blueviolet&logo=GitHub"
      alt="Build Status"
    />
  </a>
</p>

> Pix-Utils is a set of tools to parse, generate and validate payments of Brazil Instant Payment System (Pix), making fast and simple to handle charges and proccess then in your project.

<!-- 🇧🇷 🇺🇸 -->
# Features
| Feature | Status | Docs |
|:--|:--:|:--:|
| [Generate Pix QR Code: Base64 image format](#export-to-base64-image) | ✔️ | 🇧🇷 [🇺🇸](https://www-bcb-gov-br.translate.goog/estabilidadefinanceira/pix-cobranca?_x_tr_sl=pt&_x_tr_tl=en&_x_tr_hl=en&_x_tr_pto=wapp&_x_tr_hist=true)|
| Generate Pix Copia e Cola] | ✔️ | 🇧🇷 [🇺🇸](https://www-bcb-gov-br.translate.goog/estabilidadefinanceira/pix-cobranca?_x_tr_sl=pt&_x_tr_tl=en&_x_tr_hl=en&_x_tr_pto=wapp&_x_tr_hist=true) |
| [Parse PIX BRCode](#parse-brcode) | ✔️ | |
| [QR Code Estático](#create-static-pix) | ✔️| [🇧🇷](https://www.bcb.gov.br/content/estabilidadefinanceira/pix/Regulamento_Pix/II_ManualdePadroesparaIniciacaodoPix.pdf#:~:text=QR%20Code%20est%C3%A1tico%20apresenta%20um%20rol) |
| [QR Code Dinâmico](#create-dynamic-pix) | ✔️ | 🇧🇷 |
| Generate Pix Composto: recorrência | ✔️ | 🇧🇷 [🇺🇸](https://www-bcb-gov-br.translate.goog/estabilidadefinanceira/pix-automatico?_x_tr_sl=pt&_x_tr_tl=en&_x_tr_hl=en&_x_tr_pto=wapp) |

# 🚀 Usage

### Install the package in your project

```sh
yarn add pix-utils
```

### Create Static Pix

```ts
import { createStaticPix, hasError } from 'pix-utils';

const pix = createStaticPix({
  merchantName: 'Thales Ogliari',
  merchantCity: 'Sao Paulo',
  pixKey: 'nubank@thalesog.com',
  infoAdicional: 'Gerado por Pix-Utils',
  transactionAmount: 1,
});

if (!hasError(pix)) {
  const brCode = pix.toBRCode();
  // 00020126650014br.gov.bcb.pix0119nubank@thalesog.com0220Gerado por Pix-Utils52040000530398654041.005802BR5914Thales Ogliari6009Sao Paulo62070503***63046069
}
```

### Create Dynamic Pix

```ts
import { createDynamicPix, hasError } from 'pix-utils';

const pix = createDynamicPix({
  merchantName: 'Thales Ogliari',
  merchantCity: 'Sao Paulo',
  url: 'https://pix.thalesogliari.com.br',
});

if (!hasError(pix)) {
  const brCode = pix.toBRCode();
  // 00020126540014br.gov.bcb.pix2532https://pix.thalesogliari.com.br5204000053039865802BR5914Thales Ogliari6009SAO PAULO62070503***63043FD3
}
```

### Create _Composed Pix_ with static data and recurrence
```js
TbI
```

### Create _Composed Pix_ with with dynamic data (immediate or due date payment) and recurrence

### Throw errors

By default, pix-utils wont throw an error when parsing an invalid pix, but you can enable it by using the `throwIfError` function.

```js
import { createDynamicPix } from 'pix-utils';

const pix = createDynamicPix({
  merchantName: 'Thales Ogliari',
  merchantCity: 'Sao Paulo',
  url: 'https://pix.thalesogliari.com.br',
}).throwIfError();

const brCode = pix.toBRCode();
// 00020126540014br.gov.bcb.pix2532https://pix.thalesogliari.com.br5204000053039865802BR5914Thales Ogliari6009SAO PAULO62070503***63043FD3
```

### Parse BRCode

```js
const pix = parsePix(
  '00020126650014br.gov.bcb.pix0119nubank@thalesog.com0220Gerado por Pix-Utils52040000530398654041.005802BR5914Thales Ogliari6015SAO MIGUEL DO O62070503***6304059A'
);

// {
//   type: 'STATIC',
//   merchantCategoryCode: '0000',
//   transactionCurrency: '986',
//   countryCode: 'BR',
//   merchantName: 'Thales Ogliari',
//   merchantCity: 'SAO MIGUEL DO O',
//   pixKey: 'nubank@thalesog.com',
//   transactionAmount: 1,
//   infoAdicional: 'Gerado por Pix-Utils',
//   txid: '***',
//   toBRCode: [Function: toBRCode],
//   toImage: [Function: toImage]
// }
```

### Export to Base64 Image

```js
const pix = parsePix(
  '00020126650014br.gov.bcb.pix0119nubank@thalesog.com0220Gerado por Pix-Utils52040000530398654041.005802BR5914Thales Ogliari6015SAO MIGUEL DO O62070503***6304059A'
);

pix.toImage();
// data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAOQAAADkCAYAAACIV4iNAAAAAklEQVR4AewaftIAAAwHSURBVO3BQW4sy7LgQDKh/W...
```

# 🍰 Contributing

Please contribute using [GitHub Flow](https://guides.github.com/introduction/flow). Create a branch, add commits, and [open a pull request](https://github.com/thalesog/pix-utils/compare).

# 📝 License

This project is under [MIT](https://github.com/thalesog/pix-utils/blob/master/LICENSE) license.

#

<p align="center">
 Developed with 💚 by <a href="https://github.com/thalesog">@thalesog</a> 🇧🇷
</p>
