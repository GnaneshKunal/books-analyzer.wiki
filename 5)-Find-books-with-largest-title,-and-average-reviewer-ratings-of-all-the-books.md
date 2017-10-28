## Books with largest title 

```scala
  val booksWithLargestTitle = rdd
    .map(x => (
      x.get("title"),
      x.get("title")
        .toString.length
    ))
    .sortBy(_._2, ascending = false)
```

Map the rdd dataset with 2 Element Tuple of title and title's length. Sort and show the output.

## Average Ratings

```scala
val averageRatings = booksWithNoRatings
    .map(x => (1, x.get("reviewerRatings").toString.toInt))
    .reduceByKey(_ + _).first._2.toDouble / booksWithNoRatings.count()
```

Map `booksWithNoRatngs` with 2 Element Tuple of `(1, reviewerRatings)`. Then as all the keys would are 1, we can use the mapReduce style alorithm, and do a `reduceByKey` operation for all the tuples, where the final result would be `(1, totalNumOfReviews)`. As RDD is Array-like datastructure, we are getting the first element in the RDD set (which is a tuple) and converting that to a Double and dividing that result by the total number of `booksWithNoRatings`.