In the work "A NEURAL NETWORK-BASED ALGORITHM TO DETECT FALLS OF COMBAT SOLDIERS," the author promoted the data collection of soldiers performing three types of activities: daily activities, military activities involving handling a rifle, and falling activities. You can find the dataset at: [www](http://www/)....

## ### Instructions to replicate the experiments:

   ###  Structuring the repository

    ##   Clone this repository.

    *  Download the dataset and extract it into the main directory of the repository.

    * Install the necessary libraries using the command below in the main directory of the repository.
 
   ` pip install -r requirements.txt.`

###     Create the data files to train the neural network
    * Run the training_data_generator.py file found in the main directory of the repository using the command:
 python training_data_generator.py.
    The file is configured to generate the training files for the data collected with the smartwatch positioned on the left wrist. To generate the data from the chest device, comment out lines 18 and 20 of training_data_generator.py and uncomment line 19. For the right side, comment out lines 18 and 19 and uncomment line 20.
    After execution, the files will be saved in the directories inserted within the labels_and_data folder.

   ###  Execute Bayesian Optimization and neural network training
    * To better understand the training of the neural networks, here is a brief explanation of the chosen training scenarios and the labeling approaches used:

    * Scenarios:
        Scenario 1: Training using the magnitude of linear acceleration and the magnitude of angular acceleration individually:
            In this scenario, the neural networks are trained separately using only the magnitude of linear acceleration and the magnitude of angular acceleration.
            The trained neural networks will be named as follows: Sc.1-CNN1D-acc and Sc.1-CNN1D-gyr for the CNN1D networks trained with the linear and angular acceleration data, respectively; and Sc.1-MLP-acc and Sc.1-MLP-gyr for the MLP networks trained with the linear and angular acceleration data, respectively.
        Scenario 2: Training using the x, y, and z components of linear acceleration and angular acceleration individually:
            The neural networks are trained separately, each using the three components (x, y, and z) of linear acceleration and angular acceleration.
            The trained neural networks will be named as follows: Sc.2-CNN1D-acc and Sc.2-CNN1D-gyr for the CNN1D networks trained with the linear and angular acceleration data, respectively; and Sc.2-MLP-acc and Sc.2-MLP-gyr for the MLP networks trained with the linear and angular acceleration data, respectively.
        Scenario 3: Training using the magnitude of linear acceleration combined with the magnitude of angular acceleration:
            The neural networks are trained with the magnitude of linear acceleration and the magnitude of angular acceleration simultaneously.
            The trained neural networks will be named as follows: Sc.3-CNN1D for the CNN1D networks and Sc.3-MLP for the MLP networks.
        Scenario 4: Training using the x, y, and z components of linear acceleration combined with the x, y, and z components of angular acceleration:
            The neural networks are trained with the x, y, and z components of linear acceleration and the x, y, and z components of angular acceleration together.
            The trained neural networks will be named as follows: Sc.4-CNN1D for the CNN1D networks and Sc.4-MLP for the MLP networks.

    The acronyms of the neural networks for each scenario are accompanied by a "T" for the time domain or an "F" for the frequency domain. For example: Sc.1-CNN1D-acc-T for the CNN1D network trained with the linear acceleration data of scenario 1 in the time domain and Sc.1-CNN1D-acc-F for the same network trained in the frequency domain.

* Labels:

    multiple_class_label_1: Represents the approach where each activity, whether performed with or without a rifle, receives a distinct label. With the exception of activities FALL_5 and FALL_6, which receive a single label and are considered only as lateral falls regardless of the fall position. The same applies to FALL_5_with_rifle and FALL_6_with_rifle.

    multiple_class_label_2: Represents the approach in which each activity performed, regardless of whether a rifle was used or not, receives a label according to the activity. For example, activity ADL_1 receives the label 0 and encompasses standing activities recorded with and without the use of a rifle. The exception is activities FALL_5 and FALL_6, which receive a single label and are considered only as a lateral fall, regardless of the fall position.

    binary_class_label_1: Is the approach where all activities of daily living and military operations receive label 1 and falls receive label 0. However, activities 0M6 to OM8 relating to the transition to the prone firing position are considered as falling activities.

    binary_class_label_2: Is the approach where all activities of daily living and military operations receive label 1 and falls receive label 0. However, activities 0M6 to OM8 relating to the transition to the prone shooting position are not considered as fall activities and receive label 1.

* Execution of the run_of_the_neural_network_model.py file

    * Lines 8, 9, and 10 of the file are related to position variables. Uncomment the line corresponding to the data of the device position you want to train (chest, left, right).
    * Lines 12 to 15 are related to the labels. Uncomment for the labeling approach you want to use (multiple_class_label_1, multiple_class_label_2, binary_class_label_1, and binary_class_label_2).
    * In line 45, in the cenario variable, write the tag of the scenario you want to use, according to the tags listed in the neural_network_scenarios dictionary found in line 30.
    * Lines 49 and 50 are related to the type of neural network to be executed. Uncomment the line of the network you want to use (MLP or CNN1D).

* Run the file in the main directory of the repository using the command: python run_of_the_neural_network_model.py.

* The file will perform Bayesian optimization in 100 trials and, after obtaining the parameters that return the best result of the MCC metric, will use this configuration to execute 20 training sessions. The results will be saved in the subdirectory with the name of the executed scenario, inserted within a subdirectory with the name of the sensor position, inserted in the subdirectory that gets the name of the neural network type, inserted in the output directory.