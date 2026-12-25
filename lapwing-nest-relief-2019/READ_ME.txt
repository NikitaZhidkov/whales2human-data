--------------------------------------------------------------------------------------------------------

Description of the supplementary data and scripts to generate the results and visualisations, from 
  "Exchange requests by incubating Northern Lapwings females: harmonization of nest relief in territorial birds."
   by Sládeček et al. 2019  Frontiers in zoology (16:7)
For any publication making substantial use of the data, please contact Martin Sládeček (sladecek@fzp.czu.cz), as the authors welcome the opportunity for collaboration and wish to comment prior to publication.

--------------------------------------------------------------------------------------------------------

CONTENT
1. R scripts
    a) Analysis_lapwing_reliefs.R
    b) Graphical_outputs_lapwing_reliefs.R
2. Data
    a) data_lapwing.RData 

--------------------------------------------------------------------------------------------------------

1. R-scripts	
    - "Analysis_lapwing_reliefs.R" generates the results, including supplementary Tables and test of model assumptions (requires 'RData' file).
    - "Graphical_outputs_lapwing_reliefs.R" creates all Figures, including those in Supplementary information (requires 'RData' file).
	
2. data_lapwing.RData - contains two data frames (dd, hh) used in the analyses and graphical outputs
- 'dd'  contains data prepared for most of analysis.
	"ID_Nest" unique ID of the nest.
        "sex" sex of the parent incubating before given recess ("F" for female, "M" for male).
        "type_recess" define, whether given recess is exchange gap ("exch") or break ("gap"). 
        "voc" define, whether incubating parent vocalized (1) or not (0) shortly before departure. 
        "left_type" define, whether incubating parent flew away ("F") or walked away ("W").
        "bout_min" length of the incubation bout preceding given incubation recess in minutes.
        "datetime_start_bout" date and time (in POSIXct format) when an incubation bout before given incubation recess started.
        "datetime_start_recess" date and time (in POSIXct format) when given incubation recess started.
        "time_start_numeric" date and time (in POSIXct format) when an incubation bout before given incubation recess started.
        "length" length of given incubation recess in minutes.
- 'hh'  contains data for the visualization of circadian patterns in male incubation effort. 
	"ID_Nest" unique ID of the nest.
	"date" date for given hour.
	"hr" numeric hour of the day.
	"F_inc" incubation time for given hour by female in minutes.
	"M_inc" incubation time for given hour by male in minutes.
	

