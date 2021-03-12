## Install MinGW toolchain

See installation instructions at https://github.com/adrg/go-wkhtmltopdf/wiki/Install-MinGW-toolchain.

## Install wkhtmltox SDK

Download the latest installation package from https://wkhtmltopdf.org/downloads.html.

![wkhtmltox download](https://raw.githubusercontent.com/adrg/adrg.github.io/master/assets/projects/go-wkhtmltopdf/windows-install-wiki/step-1.png)

Install `wkhtmltox`. In this example, the installation directory is `C:\wkhtmltox`.

![wkhtmltox install](https://raw.githubusercontent.com/adrg/adrg.github.io/master/assets/projects/go-wkhtmltopdf/windows-install-wiki/step-2.png)

The header files and the pre-built library can be found in the installation directory.

![wkhtmltox installation directory](https://raw.githubusercontent.com/adrg/adrg.github.io/master/assets/projects/go-wkhtmltopdf/windows-install-wiki/step-3.png)

Before building your project, set the `CGO_LDFLAGS` and the `CGO_CFLAGS` environment variables, in order to make the Go build tools aware of the location of the `wkhtmltox` SDK files.

```batch
set CGO_LDFLAGS=-L{your-sdk-path}\bin
set CGO_CFLAGS=-I{your-sdk-path}\include
```

In this example, the location of the SDK files is `C:\wkhtmltox`.

![Set environment variables](https://raw.githubusercontent.com/adrg/adrg.github.io/master/assets/projects/go-wkhtmltopdf/windows-install-wiki/step-4.png)