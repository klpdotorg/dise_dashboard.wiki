In most cases the DISE codes are unchanged. For those very few cases we need to find how the DISE code changed. The steps would include - 

 - Finding schools who has different DISE codes in different years -
   - Assume 10-11 as the base and compare other years with it.
   - There will be new schools that were not in 10-11 data though. Find new DISE IDs for every academic year. The starting year will be the base year for them.
   - Same school names may have different spellings over different years, rank them according to similarity and assume they are same if similarity is close to high.
   - match cluster, block, district and pincode too. It's necessary that C/B/D matches.
 - For the schools that we dont find match over years, we have to search for school with similar names in same CBD in other years and find any matches.
 - Create database model to store the mapping

Notes -
 - What to do with schools we dont find any match for?
 - DISE ids will be different across year, what will be the primary key which will hold the yearly mapping?
    - We can start with KLPID. And run the whole process only for the schools that have KLPID.
