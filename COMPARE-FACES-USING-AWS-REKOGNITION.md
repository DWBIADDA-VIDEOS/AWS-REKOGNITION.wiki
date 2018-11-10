import boto3
client = boto3.client('rekognition')
response = client.compare_faces(
SourceImage={
'S3Object': {
'Bucket': 'dwbiadda',
'Name': 'Trump_1.jpg'
}
},
TargetImage={
'S3Object': {
'Bucket': 'dwbiadda',
'Name': 'obama_1.jpg'
}
},
SimilarityThreshold=0
)
print(response)



----------------------------------------
import boto3
def face_comparision():
    client = boto3.client('rekognition')
    response = client.compare_faces(
        SourceImage={
            'S3Object': {
                'Bucket': 'dwbiadda',
                'Name': 'Trump_1.jpg'
                }
            },
        TargetImage={
            'S3Object': {
                'Bucket': 'dwbiadda',
                'Name': 'trump_2.jpg'
                }
            }
        
    )
    return(response['FaceMatches'])
face_comparision()
for record in face_comparision():
    face = record
    confidence=face['Face']
    print ("Matched With {}""%"" Similarity".format(face['Similarity']))
    print ("With {}""%"" Confidence".format(confidence['Confidence']))
