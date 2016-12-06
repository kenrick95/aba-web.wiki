# Setting up

1. Clone project (`git clone https://github.com/kenrick95/aba-web.git`)
2. Install [miniconda](http://conda.pydata.org/miniconda.html), choose Python 3.x
3. Navigate to project folder (`cd aba-web`)
4. `conda env create -f environment.yml`
5. `activate fyp` (Windows) or `source activate fyp` (Linux)

# Running web interface
1. Using command line, navigate to project folder
2. `activate fyp` (Windows) or `source activate fyp` (Linux)
3. `python main.py`
4. Open browser and go to "localhost:5000"

# Running performance testing
1. Using command line, navigate to project folder
2. `activate fyp` (Windows) or `source activate fyp` (Linux)
3. `python perf_test.py`
4. Results are logged in `logs/PerfTests.log`

# Running local unit testing
1. Using command line, navigate to project folder
2. `activate fyp` (Windows) or `source activate fyp` (Linux)
3. `python -m unittest`
4. Results are logged in `logs/Tests.log`
