# Installation Guide

The exp framework currently supports generating datasets based on pandas DataFrames and training networks using TensorFlow2.
But, since there are many ways to install python and TensorFlow2, we'll cover two scenarios: installing everything from scratch and using exp on your project.

## Installing exp on Windows and running the samples:

1. Install git for Windows: [https://git-scm.com/download/win](https://git-scm.com/download/win)
1. Install Python 3: [https://www.python.org/downloads/windows/](https://www.python.org/downloads/windows/) \
Notice that TensorFlow2 supports versions from 3.8 to 3.11.
1. Open git bash and clone this repo: \
`git clone [https://github.com/cherullo/exp.git](https://github.com/cherullo/exp.git)`
1. Change your directory to the repo’s root and create a [python virtual environment](https://docs.python.org/3/library/venv.html): \
`python -m venv ./`
1. Activate the virtual environment: \
`source Scripts/activate`
1. Update pip: \
`python -m pip install --upgrade pip`
1. Install TensorFlow2 and its [DirectML Plugin](https://learn.microsoft.com/en-us/windows/ai/directml/gpu-tensorflow-plugin). Although it’s not the most optimized solution, it’s much faster than CPU training, it’s very easy to install and works with every GPU:
    1. Install Tensorflow2 CPU: \
    `pip install tensorflow-cpu==2.10`
    1. Install the DirectML plugin: \
    `pip install tensorflow-directml-plugin`
1. Install all the package dependencies in requirements.txt: \
`pip install -r requirements.txt`
1. Go to the src/ subdirectory and set PYTHONPATH: \
`cd src/` \
`export PYTHONPATH=$(pwd)`
1. Run a sample: \
`python examples/filtering/filter_by_column.py`

Explore more [examples](https://github.com/cherullo/exp/tree/develop/src/examples).

## Using exp on your project

1. Download the exp source files.
1. Add the src/ directory to your project's PYTHONPATH.
1. Manually install the package dependencies in requirements.txt, noticing that the dependencies:
    1. Have specific version numbers. Be careful not to downgrade any package in your project.
    1. Are grouped by usage, so you can install only what suits your use case.