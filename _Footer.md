# How to use TensorBoard
## On GPU:
run python steer_analysis.py. It will create logs/date_time directory automatically.
To see the outputs from TB, "tensorboard --logdir directory name (e.g. date_time)". However, this might be slow , if one uses ssh connection.
In this case, one can create tar.gz file of the directory by tar zcvf command and download it to your personal laptop.
## On your PC:
After downloading, tar zxvf and one can try "tensorboard --logdir directory name" on the laptop.
"tensorboard" command will show a link. Just copy and paste it on your web browser. GUI will appear and one can play with it.