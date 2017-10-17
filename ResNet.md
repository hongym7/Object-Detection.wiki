- Residual Connection  
 `    # conv_2x
    for i in range(3):
        x0 = x
        x = Conv2D(x, [3, 3, 64, 64], [1, 1, 1, 1], 'SAME', name='conv2_'+str(i+1)+'a')
        x = BatchNorm(x, is_train, name='bn2_'+str(i+1)+'a')
        x = tf.nn.relu(x, name='relu2_'+str(i+1)+'a')
        
        x = Conv2D(x, [3, 3, 64, 64], [1, 1, 1, 1], 'SAME', name='conv2_'+str(i+1)+'b')
        x = BatchNorm(x, is_train, name='bn2_'+str(i+1)+'b')
        x = tf.nn.relu(x, name='relu2_'+str(i+1)+'b')
        x += x0`