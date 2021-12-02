## Add a dataset

To add a dataset you need to edit the settings.json file. When opened the first thing you want to do is sort the code. With VS Code you can do this by pressing the buttons Shift + Alt + F. When the code is sorted find the value "cardio_train.csv". Once you find it paste the template below above "cardio_train.csv". Now you can edit the name of the dataset, it's values and the mapping of the dataset.

    "template.csv": {
        "dataset_values": [
          "column1",
          "column2",
          "etc."
        ],
        "label": "dataset label",
        "mapping": {
          "column1": { "min": "integer_min", "max": "integer_max"},
          "column2": { "min": "integer_min", "max": "integer_max"},
          "etc.": { "min": "integer_min", "max": "integer_max"}
        }
    },

![settings.json.png](https://github.com/MathijsTak/Pacemaker-ai/blob/main/wiki%20pictures/settings.json.png?raw=true)