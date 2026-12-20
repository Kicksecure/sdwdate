## SPDX-FileCopyrightText: ENCRYPTED SUPPORT LLC <adrelanos@kicksecure.com>
## SPDX-License-Identifier: AGPL-3.0-or-later

## AI-Assisted

## ClusterFuzzLite Python Dockerfile.
## https://google.github.io/clusterfuzzlite/build-integration/python-lang/

## Image: gcr.io/oss-fuzz-base/base-builder-python -- the canonical Python base
## for OSS-Fuzz / ClusterFuzzLite, published by Google's OSS-Fuzz project. The
## language guide tells integrators to use this exact path:
##   https://github.com/google/oss-fuzz/tree/master/infra/base-images/base-builder-python
##   https://google.github.io/oss-fuzz/getting-started/new-project-guide/python-lang/
##
## The digest MUST match across our Python CFLite packages (privleap, sdwdate,
## helper-scripts) -- a developer-meta-files-tests check FAILS if they diverge.
## :latest stays matched to clusterfuzzlite-run-fuzzers:v1's ABI (Ubuntu 20.04 /
## glibc 2.31), so binaries built here land cleanly in the run container. Do not
## pin to an ubuntu-24-04 tag without also forking CFLite's run image (see
## google/clusterfuzzlite#145 / #146). Refresh all three in one digest swap when
## OSS-Fuzz republishes :latest at a new ABI.
FROM gcr.io/oss-fuzz-base/base-builder-python@sha256:9dd557a4ba0e0cdfbeabc0bb115c98896f2dab68c3e8f301abf169469b8b5ef5

## The fuzz harnesses + corpus live in org-ai-assisted/dist-ai (the single
## source for sdwdate's test/fuzz logic), NOT this package. Clone them at build
## time: the CFLite build context is this repo's git tree, so a workspace
## checkout never reaches the COPY below. dist-ai is public; @ai is the org's
## live integration line (master lags), matching every reusable-workflow caller.
## build.sh compiles the SAME atheris harnesses the in-process
## sdwdate-tests-fuzz-atheris lane runs.
RUN git clone --depth 1 --branch ai \
      https://github.com/org-ai-assisted/dist-ai "$SRC/dist-ai"

## Drop in the pinned portable CPython 3.13.5 + build toolchain from dist-ai's
## single source (usr/share/clusterfuzzlite-lib), so the fuzzers freeze under the
## SAME interpreter users run (Debian Trixie's 3.13.5). sdwdate's plain-3.x
## parsers also parse under the base 3.11, but freezing under 3.13.5 keeps
## interpreter fidelity with production. build.sh puts /opt/python/bin on PATH.
RUN bash "$SRC/dist-ai/usr/share/clusterfuzzlite-lib/install-portable-cpython.sh"

COPY . $SRC/sdwdate
COPY .clusterfuzzlite/build.sh $SRC/build.sh
WORKDIR $SRC/sdwdate
