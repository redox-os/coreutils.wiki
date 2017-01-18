Welcome to the redox coreutils wiki!
This page is started to move some text from issues that are really documentation. There is no shape plan yet but let's hope it grows.

why not use uutils/coreutils? (see also #118)
We have the option but not all syscall for those packages are available and these are specifically written for unix (and to some degree windows). Our coreutils are as far as we can tell usable on unix as well.

testing as stated in #59
test files should go under ./test/ for use as integration tests. code should have regular rust-tests in the relevant files.