model.fit(...) prints a row for each epoch, typically showing:

loss: how wrong the model’s predictions are on the training data; lower is better.

accuracy: the proportion of training images it classified correctly; higher is better.

val_loss and val_accuracy: the same measures on the 10% of training images held out for validation. These help show whether the model is learning patterns that generalize beyond its training examples.

At the end, model.evaluate(...) measures performance on the separate test set. The printed Test accuracy: 0.99 would mean about 99% of the test images were classified correctly. Your actual number will vary slightly by run.

If training accuracy keeps improving but validation accuracy stalls or falls, the model may be overfitting. The test score is the best single summary of how it performed on unseen MNIST images, but it does not guarantee the same accuracy on different handwriting or image conditions.
