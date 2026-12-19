# Model Architecture:

as a start I will choose a pre trained model, I might experiment with my own model later for learning purposes.

I will retrain the model on my own data set of charlie and oscar. 

The model needs to be light, as even though the training will run on my M1 MacBook, the actual deployment will be done on the Raspi 4.

The First model to try out would be MobileNet V2, with a bit of preprocessing we should be extract sufficient features to tell the two apart. 


# Pre processing:

As the first prototyping phase I will assume that the detection would be focused on the faces of the cats
Oscar and Charlie are brothers, however we have multiple features that differentiate them from one another - they are a british shorthair scottish fold mix
in short as their nicknames, one has flopped ears -> Floppy aka Oscar
the other is british short hair and a bit on the chubby side -> Chubchubs aka Charlie

That being said, the focus will be on the head and ears. We should be able to extract detirmnistic feature vectors to tell them