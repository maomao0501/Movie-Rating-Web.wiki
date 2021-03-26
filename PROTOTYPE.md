Welcome to the Movie-Rating-Web wiki!

Describe the API:

GET/search/movie

We use https://api.themoviedb.org/3/search/movie?api_key=<<api_key>> to search a movie by title and IMDB id.

The search criteria:

We need the ${title} and ${id} in the JSON file.


Example queries(Summary results):

https://api.themoviedb.org/3/search/movie?api_key=481adc0fe1fe4c92d90b3afd667e5e1c&query=Jack+Reacher

https://api.themoviedb.org/3/movie/24428?api_key=481adc0fe1fe4c92d90b3afd667e5e1c


Expected results(Details results):

{"page":1,"results":[{"adult":false,"backdrop_path":"/k7h4RNAarfOrF2r2YMN0P2FQSr4.jpg","genre_ids":[80,18,53,28],"id":75780,"original_language":"en","original_title":"Jack Reacher","overview":"When a gunman takes five lives with six shots, all evidence points to the suspect in custody. On interrogation, the suspect offers up a single note: \"Get Jack Reacher!\" So begins an extraordinary chase for the truth, pitting Jack Reacher against an unexpected enemy, with a skill for violence and a secret to keep.","popularity":29.7,"poster_path":"/zlyhKMi2aLk25nOHnNm43MpZMtQ.jpg","release_date":"2012-12-20","title":"Jack Reacher","video":false,"vote_average":6.5,"vote_count":5156},{"adult":false,"backdrop_path":"/ww1eIoywghjoMzRLRIcbJLuKnJH.jpg","genre_ids":[28],"id":343611,"original_language":"en","original_title":"Jack Reacher: Never Go Back","overview":"Jack Reacher must uncover the truth behind a major government conspiracy in order to clear his name. On the run as a fugitive from the law, Reacher uncovers a potential secret from his past that could change his life forever.","popularity":30.746,"poster_path":"/wxLUQ1pIms3HAlVGYvEG9zg2kDs.jpg","release_date":"2016-10-19","title":"Jack Reacher: Never Go Back","video":false,"vote_average":5.8,"vote_count":3518}],"total_pages":1,"total_results":2}

{"adult":false,"backdrop_path":"/nNmJRkg8wWnRmzQDe2FwKbPIsJV.jpg","belongs_to_collection":{"id":86311,"name":"The Avengers Collection","poster_path":"/bvjltR2nDuhf1NlnwCrgNwvHuIh.jpg","backdrop_path":"/zuW6fOiusv4X9nnW3paHGfXcSll.jpg"},"budget":220000000,"genres":[{"id":878,"name":"Science Fiction"},{"id":28,"name":"Action"},{"id":12,"name":"Adventure"}],"homepage":"http://marvel.com/avengers_movie/","id":24428,"imdb_id":"tt0848228","original_language":"en","original_title":"The Avengers","overview":"When an unexpected enemy emerges and threatens global safety and security, Nick Fury, director of the international peacekeeping agency known as S.H.I.E.L.D., finds himself in need of a team to pull the world back from the brink of disaster. Spanning the globe, a daring recruitment effort begins!","popularity":143.401,"poster_path":"/RYMX2wcKCBAr24UyPD7xwmjaTn.jpg","production_companies":[{"id":420,"logo_path":"/hUzeosd33nzE5MCNsZxCGEKTXaQ.png","name":"Marvel Studios","origin_country":"US"},{"id":4,"logo_path":"/fycMZt242LVjagMByZOLUGbCvv3.png","name":"Paramount","origin_country":"US"}],"production_countries":[{"iso_3166_1":"US","name":"United States of America"}],"release_date":"2012-04-25","revenue":1518815515,"runtime":143,"spoken_languages":[{"english_name":"English","iso_639_1":"en","name":"English"},{"english_name":"Hindi","iso_639_1":"hi","name":"हिन्दी"},{"english_name":"Russian","iso_639_1":"ru","name":"Pусский"}],"status":"Released","tagline":"Some assembly required.","title":"The Avengers","video":false,"vote_average":7.7,"vote_count":24322}
