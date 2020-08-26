# How to use TensorBoard

## On GPU:
```
python steer_analysis.py
```

It will create `logs/date_time` directory automatically.

To see the outputs from TB:
```
tensorboard --logdir [directory_name, e.g. date_time]
```

This might be slow if one uses ssh connection.

In this case, one can create tar.gz file of the directory by `tar -zcvf` command and download it to your personal laptop.

## On your PC:

After downloading:
```
tar -zxvf [file_name]
tensorboard --logdir [directory_name]
```

Copy and paste to your web browser the TensorBoard link provided by the last command. GUI will appear and one can play with it.
