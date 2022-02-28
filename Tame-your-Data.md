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

  
  
2. Recode values


... :eclipse :: replacements ex .x

  # Find-and-replace

  >bakeoff %>%
     >distinct(result)


 -->1. This is how to recode()
  >young_bakers %>%
    >mutate(stu_label = recode(student, '0' = "other", 
                                    .default = "student"))

  ==> find the value on the left and replace it on the right. 


  -->2. This is how to recode() with NA
  >young_bakers %>%
    >mutate(stu_label = recode(student, '0' = NA_character_, 
                                    .default = "student"))

  ==> find the value on the left and replace it on the right. 

  -->3. This is how to recode() multiple values
  >young_bakers %>%
    >mutate(stu_label = recode(student, '0' = NA_character_, 
                               '2' = "law/med",     
                               .default = "student"))

  ==> find the value on the left and replace it on the right. 

  --> 4. Convert to NA only
  >young_bakers %>%
    >mutate(student = na_if(student, 0))

  ==> find the value on the left and replace it on the right. 


  --> 5. Count the distinct values in the nut variable, sorting the result based on the number of rows. 
   > desserts %>% 
     > count(nut, sort = TRUE)


  --> 6. Edit code to recode "no nut" as missing
   > desserts_2 <- desserts %>%
     > mutate(nut = recode(nut, "filbert" = "hazelnut",
                               "no nut" = NA_character_))


  --> 7. Count rows again
   > desserts_2 %>%
     > count(nut, sort = TRUE)


3. Select Variables
   1) Usage
   > select(.data, ...)
   2) Select
   >young_bakers2 %>%
    > select(baker, series_winner)
   3) Select() a range of variables
   > young_bakers2 %>%
     > select(baker:technical_winner)
   4) Drop variables
   > young_bakers2 %>%
    > select(-technical_winner)
   5) select() helpers: starts_with()
   > young_bakers2 %>%
     > select(baker, starts_with("series"))
   6) select() helpers : ends_with() <- reorder them
   > young_bakers2 %>%
     >select(ends_with("winner"), baker)
   
   7) select() helpers: contains()
     > young_bakers2 %>%
       > select(contains("bake"))

   8) combine helper functions
   > young_bakers2 %>%
     > select(contains("bake"))

   9) filter() versus select()
   > young_bakers2 %>%
     >filter(series_winner ==1 | series_rummer_up == 1)

   > young_bakers2 %>%
     > select(baker, starts_with("series"))



4. Tame variable names 

   1) Select() and change variable names 

  > young_bakers3 %>%
    > select(baker, tech_1 = tre1) 

  => original name is on the right side and new one is on the left side.


   2) set prefix name replacing the original ones
  
   > young_bakers3 %>%
     > select(baker, tech_ = tre1:tre3)

  => tre1 will turn into tech_1, tre2 -> tech_2, tre3 -> tech_3


   3) change names for a variable range

   > young_bakers3 %>%
      >select(baker, tech_ = starts_with("tr"),
          > result_ = starts_with("rs")) 

   4) select() and change names without reordering

   > young_bakers3 %>%
      > select(everything(), tech_ = starts_with("tr"),
              >result_ = starts_with("rs"))


   5) clean all variable names

   > library(janitor)
   > young_baker3 %>%
      > clean_names()
 

   

  




  