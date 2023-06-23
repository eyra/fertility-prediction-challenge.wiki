# Frequently Asked Questions

## How to fork and clone this repository?

To fork and clone [this repository](https://github.com/eyra/fertility-prediction-challenge), follow these steps:

1. On the [GitHub page](https://github.com/eyra/fertility-prediction-challenge) click the "Fork" button in the top right corner of the page.
2. Select the account or organization where you want to fork the repository.
3. Wait for the forking process to complete.
4. Once the forking process is complete, you will have a copy of the repository
   in your own GitHub account or organization.
5. After forking the repository, use [GitHub desktop](https://docs.github.com/en/desktop/contributing-and-collaborating-using-github-desktop/adding-and-cloning-repositories/cloning-a-repository-from-github-to-github-desktop) or the following command to clone it to your local machine:

```bash
git clone https://github.com/<your-username>/fertility-prediction-challenge.git
```


## How to add dependencies?

Dependencies need to be added to the `environment.yml`. They can be copied from
the output of the following command:

```bash
conda env export
```

## How to evaluate your method?

To score your predictions you can use the [script](https://github.com/eyra/fertility-prediction-challenge/blob/master/src/script.py) in scoring mode. Run the score
part of the script using the following command:

```bash
python src/script.py predict data/fake_data.csv --out=predictions.csv
python src/script.py score predictions.csv data/fake_data_ground_truth.csv 
```

Replace `predictions.csv` and `data/test_data_liss_2_subjects_ground_truth.csv`
with the paths to your prediction and ground truth files.

After running the command, an output csv file will be created with the performance scores, 
measuring F1 score, precision, recall and overall accuracy as explained [here](https://github.com/eyra/fertility-prediction-challenge#leaderboards).

## How to test your implementation?

You can test your implementation either via Docker or directly via anaconda.

### Docker

First, install Docker from [their website](https://www.docker.com).
To test your implementation via Docker, build the Docker image:

```bash
docker build -t eyra-rank .
```

Then, run the Docker container:

```bash
docker run eyra-rank
```

This should run the script with the example data. You can run it against other data
using:

```bash
docker run -v "$(pwd)/data:/data"  eyra-rank predict /data/test_data_liss_2_subjects.csv
```

### Anaconda

To test your implementation directly via anaconda, first create a new conda environment:

```bash
conda env create -f environment.yml --no-default-packages
conda activate eyra-rank
```

Then, run the script:

```bash
python3 src/script.py predict data/test_data_liss_2_subjects.csv
```
