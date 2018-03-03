Using GPUs 
Allowing GPU memory growth


    config = tf.ConfigProto()
    config.gpu_options.allow_growth = True

    cost = tf.reduce_mean(cost_i)
    train = tf.train.GradientDescentOptimizer(0.01).minimize(cost)

    sess = tf.Session(config=config)   # sess = tf.Session()
    sess.run(tf.global_variables_initializer())
