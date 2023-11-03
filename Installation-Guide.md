# Installation Guide

The exp framework currently supports generating datasets based on pandas DataFrames and training networks using TensorFlow2.
But, since there are many ways to install python and TensorFlow2, we'll cover two scenarios: installing everything from scratch and using exp on your project.

## Installing exp on Windows and running the samples:

1. Install git for Windows: [https://git-scm.com/download/win](https://git-scm.com/download/win)
2. Install python 3. Notice that TensorFlow2 supports versions from 3.8 to 3.11. \
[https://www.python.org/downloads/windows/](https://www.python.org/downloads/windows/)
3. Open git bash and clone this repo: \
`git clone [https://github.com/cherullo/exp.git](https://github.com/cherullo/exp.git)`
4. Change your directory to the repo’s root and create a [python virtual environment](https://docs.python.org/3/library/venv.html): \
`python -m venv ./`
5. Activate the virtual environment: \
`source Scripts/activate`
6. Update pip: \
`python -m pip install --upgrade pip`
7. Install TensorFlow2 and its [DirectML Plugin](https://learn.microsoft.com/en-us/windows/ai/directml/gpu-tensorflow-plugin). Although it’s not the most optimized solution, it’s much faster than CPU training, it’s very easy to install and works with every GPU:
    1. Install Tensorflow2 CPU: \
    `pip install tensorflow-cpu==2.10`
    2. Install the DirectML plugin: \
    `pip install tensorflow-directml-plugin`
8. Install all the package dependencies in requirements.txt:
`???`
9. Run a sample:
`python src/examples/filtering/filter_by_column.py`

Explore more [examples](https://github.com/cherullo/exp/tree/develop/src/examples).

## Using exp on your project

1. Download the exp source files.
2. Add the src/ directory to your project's PYTHON_PATH.
3. Manually install the package dependencies in requirements.txt, noticing that the dependencies:
  * Have specific version numbers. Be careful not to downgrade any package in your project.
  * Are grouped by usage, so you can install only what suits your use case.