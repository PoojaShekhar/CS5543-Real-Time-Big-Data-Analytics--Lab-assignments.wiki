Development of Simple **Kafka -Storm** Application

* Implement a client application for your video data, where the features, key frame and metadata is extracted and sent over to Storm using Kafka. 

* The Storm performs different analytics such as number of key frame, number of sift features for particular video on the data received from the Kafka Spout.  Make sure to have multiple bolts to perform different analytics.


I implemented this video application without storm in the architecture.

Video --> Consumed by Kafka Producer(Extracts frames of the video-->Extracted sift features and metadata sent to mlab --> Kafka Consumer pulls the data from **mlab** and **decodes/reconstructs** the video

At Kafka Producer metadata of the video was generated and posted to mlab.

![mlab](https://github.com/PoojaShekhar/CS5543-Real-Time-Big-Data-Analytics--Lab-assignments/blob/master/Documentation/Lab6/DataPostedToMLabByKafkaConsumer.png)

![Metadat](https://github.com/PoojaShekhar/CS5543-Real-Time-Big-Data-Analytics--Lab-assignments/blob/master/Documentation/Lab6/metadata.txt)
