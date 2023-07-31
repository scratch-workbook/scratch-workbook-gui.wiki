## Installation

```shell
# Link
cd ../scratch-workbook-vm && yarn install && yarn link
# cd ../scratch-workbook-blocks && yarn install && yarn link  # Python 2 required
# cd ../scratch-workbook-render && yarn install && yarn link

# Install
cd ../scratch-workbook-gui \
&& yarn link scratch-vm \
&& yarn install
```

## Running

```shell
yarn install
```

Go to http://localhost:8601/ in your browser.

### Troubleshooting

**Errors due to Node and OpenSSL version**

```
Error: error:0308010C:digital envelope routines::unsupported
```

Set the environment variable `NODE_OPTIONS` to `--openssl-legacy-provider`

```shell
export NODE_OPTIONS=--openssl-legacy-provider
```