db.user_connections.aggregate([{'$match':{'$text':{'$search':'jquery'}}}]);



count/rating

db.user_connections.aggregate([{'$match':{'$text':{'$search':'jquery'}}},{ $group: { _id: { $meta: "textScore" }, count: { $sum: 1 } } }])