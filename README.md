About onnxruntime-ep-openvino-feedstock
=======================================

Feedstock license: [BSD-3-Clause](https://github.com/ramona-oss/onnxruntime-ep-openvino-feedstock/blob/main/LICENSE.txt)

Home: https://github.com/onnxruntime/onnxruntime-ep-openvino

Package license: MIT

Summary: OpenVINO Execution Provider plugin for ONNX Runtime

The OpenVINO Execution Provider as an ONNX Runtime plugin EP: a single shared
library that any ONNX Runtime 1.23+ application can load with
register_execution_provider_library, to run models on Intel CPUs, GPUs and
NPUs through OpenVINO.

Current build status
====================


<table><tr>
    <td>GitHub Actions</td>
    <td>
      <a href="https://github.com/ramona-oss/onnxruntime-ep-openvino-feedstock/actions/workflows/conda-build.yml">
        <img src="https://github.com/ramona-oss/onnxruntime-ep-openvino-feedstock/actions/workflows/conda-build.yml/badge.svg?event=push&branch=main">
      </a>
    </td>
  </tr>
</table>

Current release info
====================

| Name | Downloads | Version | Platforms |
| --- | --- | --- | --- |
| [![Conda Recipe](https://img.shields.io/badge/recipe-onnxruntime--ep--openvino-green.svg)](https://anaconda.org/ramonaoptics/onnxruntime-ep-openvino) | [![Conda Downloads](https://img.shields.io/conda/dn/ramonaoptics/onnxruntime-ep-openvino.svg)](https://anaconda.org/ramonaoptics/onnxruntime-ep-openvino) | [![Conda Version](https://img.shields.io/conda/vn/ramonaoptics/onnxruntime-ep-openvino.svg)](https://anaconda.org/ramonaoptics/onnxruntime-ep-openvino) | [![Conda Platforms](https://img.shields.io/conda/pn/ramonaoptics/onnxruntime-ep-openvino.svg)](https://anaconda.org/ramonaoptics/onnxruntime-ep-openvino) |

Installing onnxruntime-ep-openvino
==================================

Installing `onnxruntime-ep-openvino` from the `ramonaoptics` channel can be achieved by adding `ramonaoptics` to your channels with:

```
conda config --add channels ramonaoptics
conda config --set channel_priority strict
```

How to use
----------

<details>
<summary>With conda</summary>

```
conda install onnxruntime-ep-openvino
```

</details>

<details>
<summary>With mamba</summary>

```
mamba install onnxruntime-ep-openvino
```

</details>

<details>
<summary>With pixi</summary>

```
# for adding to your local project
pixi add onnxruntime-ep-openvino
# for installing globally
pixi global install onnxruntime-ep-openvino
```

</details>

Search package versions
-----------------------

It is possible to list all of the versions of `onnxruntime-ep-openvino` available on your platform:

<details>
<summary>With conda</summary>

```
conda search onnxruntime-ep-openvino --channel ramonaoptics
```

</details>

<details>
<summary>With mamba</summary>

```
mamba search onnxruntime-ep-openvino --channel ramonaoptics
```

</details>

<details>
<summary>With pixi</summary>

```
pixi search onnxruntime-ep-openvino --channel ramonaoptics
```

</details>

<details>
<summary>With mamba repoquery, which may provide more information</summary>

```
# Search all versions available on your platform:
mamba repoquery search onnxruntime-ep-openvino --channel ramonaoptics

# List packages depending on `onnxruntime-ep-openvino`:
mamba repoquery whoneeds onnxruntime-ep-openvino --channel ramonaoptics

# List dependencies of `onnxruntime-ep-openvino`:
mamba repoquery depends onnxruntime-ep-openvino --channel ramonaoptics
```

</details>




Updating onnxruntime-ep-openvino-feedstock
==========================================

If you would like to improve the onnxruntime-ep-openvino recipe or build a new
package version, please fork this repository and submit a PR. Upon submission,
your changes will be run on the appropriate platforms to give the reviewer an
opportunity to confirm that the changes result in a successful build. Once
merged, the recipe will be re-built and uploaded automatically to the
`ramonaoptics` channel, whereupon the built conda packages will be available for
everybody to install and use from the `ramonaoptics` channel.
Note that all branches in the ramona-oss/onnxruntime-ep-openvino-feedstock are
immediately built and any created packages are uploaded, so PRs should be based
on branches in forks, and branches in the main repository should only be used to
build distinct package versions.

In order to produce a uniquely identifiable distribution:
 * If the version of a package **is not** being increased, please add or increase
   the [``build/number``](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html#build-number-and-string).
 * If the version of a package **is** being increased, please remember to return
   the [``build/number``](https://docs.conda.io/projects/conda-build/en/latest/resources/define-metadata.html#build-number-and-string)
   back to 0.

Feedstock Maintainers
=====================

* [@hmaarrfk](https://github.com/hmaarrfk/)

