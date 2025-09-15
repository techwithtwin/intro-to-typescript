---
sidebar_position: 2
---

# Setting up Dev Environment

:::note

If you are not coding along this website is enough you can just use it.

:::

Here are some of the tools you will need if you want to follow along.

- Volta - this is what I use to install my dependencies [find it here](https://volta.sh)
- node js can be installed with `volta install node@lts`
- pnpm - can be installed with `volta install pnpm`
  
## Clone the Repository

Clone [this](https://github.com/techwithtwin/ts-intro) repository which has the initial code setup.

After cloning, run `pnpm i` to install the dependency

To build the project run `pnpm build` and to build and watch run `pnpm dev`

Finally, to run the transpiled typescript using node run `node dist/index.js` **Make sure that you have either built or watched.**


