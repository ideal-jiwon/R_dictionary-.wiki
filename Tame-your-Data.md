How to convert the data type 
Type Casting

1. Cast Column Types
     ##The readr package
    > library(readr) 
     ##read_csv()
    > ?read_csv 
     ##Usage
    > read_csv(file, col_names = TRUE,
                 > col_types = NULL,
                 > locale = default_locale()) 

 

  #bakers_tame [ Tame versus raw bakers ] 

    > bakers_tame %>% dplyr::slice(1:4)

<img width="661" alt="Screen Shot 2022-02-27 at 2 36 10 PM" src="https://user-images.githubusercontent.com/98487537/155897022-72d54288-58bf-4987-8d41-23e346570e56.png">

   > bakers_raw %>%  dplyr::slice(1:4) //**character **

<img width="657" alt="Screen Shot 2022-02-27 at 2 36 19 PM" src="https://user-images.githubusercontent.com/98487537/155897027-000daf1f-ffa1-4333-b20a-e9f70daf31df.png">

  # parse_numbers() # view the number 

   >bakers_raw %>% dplyr::slice(1:4)
   >parse_number("36 years")

  # From parsing to casting

   >bakers_tame <- read_csv(file = "bakers.csv",
                             col_types = cols(age = col_number()))
   >bakers_tame %>% slice(1:4)

  # parse_date()
    
   > ?parse_date
   > parse_date("14 August 2012", format = "%d %B %Y")

  # Parse functions in readr 
<img width="619" alt="Screen Shot 2022-02-27 at 2 48 44 PM" src="https://user-images.githubusercontent.com/98487537/155897491-17d00190-9842-4566-8a80-6a2dbf4d350c.png">

  
  








  