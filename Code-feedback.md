
## Centralized code for common tasks

In general, the length of the Jupyter notebooks can be greatly reduced by placing commonly used code across countries into one code base that you import. It could be called `analysis`, for example and would live in a file called `analysis.py`. Then, whenever you use use its code elsewhere, you'd simply import methods by writing

    from analysis importy xyz

## Methods
Methods make life a lot simpler. They mean that code can be re-used and can be tested. One example is this chunk of code:
```
#Responded 
count_responded = current_data_reply['responded'].sum()
count_responded_prev = previous_q_data_reply['responded'].sum()
if count_responded > 0:perc_responded_total_replies = round((count_responded / count_replies) * 100)
else:perc_responded_total_replies = 0 
if count_responded_prev > 0:perc_responded_total_replies_prev = round((count_responded_prev / count_replies_prev) * 100)
else:perc_responded_total_replies_prev = 0 
# Determine percentage change in % o(proportion) 
if count_responded_prev == 0:
    if count_responded > 0:
        perc_chng_responded = 100
    else:perc_chng_responded = '0' 
else:perc_chng_responded = round(((perc_responded_total_replies - perc_responded_total_replies_prev) / perc_responded_total_replies_prev) * 100)
# change statement
if isinstance(perc_chng_responded, int) and perc_chng_responded > 0:
    chng_responded_provider = "increased"
elif isinstance(perc_chng_responded, int) and perc_chng_responded < 0:
    chng_responded_provider = "decreased"
else:chng_responded_provider = "unchanged"
perc_chng_responded = abs(perc_chng_responded)
```
You could create a method that would handle this like:

	def get_perc_chng_responded(current_data_reply, previous_q_data_reply):
	    count_responded = current_data_reply['responded'].sum()
	    count_responded_prev = previous_q_data_reply['responded'].sum()
	    if count_responded > 0:perc_responded_total_replies = round((count_responded / count_replies) * 100)
	    else:perc_responded_total_replies = 0 
	    if count_responded_prev > 0:perc_responded_total_replies_prev = round((count_responded_prev / count_replies_prev) * 100)
	    else:perc_responded_total_replies_prev = 0 
	    # Determine percentage change in % o(proportion) 
	    if count_responded_prev == 0:
	        if count_responded > 0:
	            perc_chng_responded = 100
	        else:perc_chng_responded = '0' 
	    else:perc_chng_responded = round(((perc_responded_total_replies - perc_responded_total_replies_prev) / perc_responded_total_replies_prev) * 100)
	    # change statement
	    if isinstance(perc_chng_responded, int) and perc_chng_responded > 0:
	        chng_responded_provider = "increased"
	    elif isinstance(perc_chng_responded, int) and perc_chng_responded < 0:
	        chng_responded_provider = "decreased"
	    else:chng_responded_provider = "unchanged"
	    return abs(perc_chng_responded)
	
## Using methods
Once you start to create methods, you can import them between different Python files. The code above can be used by doing:

	from analysis import get_perc_chng_responded
	perc_chng_responded = get_perc_chng_responded(current_data_reply, previous_q_data_reply)
	
## Using parameters with  methods
If you begin to use methods, you don't need to create associated variables for a large number of ranked values, as outlined below. See the following section for how to import these from a central Python file.

    # REPLIES RANKING & RATES FOR SECTOR
    sort_df_sector_replies = df_sector_replies.sort_values(by='ticket', ascending=False).round(1)
    sector_replies_rate_1 = sort_df_sector_replies.iloc[0]
    sector_replies_rate_1_name = sector_replies_rate_1 ['sector']
    sector_replies_rate_1_value = sector_replies_rate_1 ['ticket']
    sector_replies_rate_1_perc_total = sector_replies_rate_1 ['ticket_perc_total_replies']
    
    sector_replies_rate_2 = sort_df_sector_replies.iloc[1]
    sector_replies_rate_2_name = sector_replies_rate_2 ['sector']
    sector_replies_rate_2_value = sector_replies_rate_2 ['ticket']
    sector_replies_rate_2_perc_total = sector_replies_rate_2 ['ticket_perc_total_replies']
    
    sector_replies_rate_3 = sort_df_sector_replies.iloc[2]
    sector_replies_rate_3_name = sector_replies_rate_3 ['sector']
    sector_replies_rate_3_value = sector_replies_rate_3 ['ticket']
    sector_replies_rate_3_perc_total = sector_replies_rate_3 ['ticket_perc_total_replies']

You can create a method that returns these values, so when you need to call them in your analysis code you just use the method. The method could look like:

    def get_sector_replies_rate(df_sector_replies, position):
    	sort_df_sector_replies = df_sector_replies.sort_values(by='ticket', ascending=False).round(1)
		values_dict = 
		{
			name :  sort_df_sector_replies.iloc[position]['sector']
			value : sort_df_sector_replies.iloc[position]['ticket']
			pct_total : sort_df_sector_replies.iloc[position]['ticket_perc_total_replies']
		}
		return values_dict

When you want to use this method, you do:

    from analysis import get_sector_replies_rate
    get_sector_replies_rate(df_sector_replies, position = 0).name

An additional benefit of this is that values you don't use don't take up any space in your analysis code.

## "One lining" [not finished, need to find a better example]
There a number of sequential lines of codes with lots of intermediate variables that you can just make into one statement. The downside of this is that it decreases readability to a certain degree, and can be harder to troubleshoot.

For example:

    sorted_df_sector_received = df_merged_sector_received.sort_values(by='chng_received_rate', ascending=False)
    sector_received_rate_1 = sorted_df_sector_received.iloc[0]
    sector_received_rate_1_name = sector_received_rate_1['sector']
    sector_received_rate_1_value = sector_received_rate_1['chng_received_rate']
    sector_received_rate_1_value_chng = "increased" if sector_received_rate_1_value > 0 else "decreased"
    sector_received_rate_1_value = abs(sector_received_rate_1_value)

Can be re-written as:

    sorted_df_sector_received = df_merged_sector_received.sort_values(by='chng_received_rate', ascending=False)
    sector_received_rate_1 = sorted_df_sector_received.iloc[0]
    sector_received_rate_1_name = sector_received_rate_1['sector']
    sector_received_rate_1_value = sector_received_rate_1['chng_received_rate']
    sector_received_rate_1_value_chng = "increased" if sector_received_rate_1_value > 0 else "decreased"
    sector_received_rate_1_value = abs(sector_received_rate_1_value)

## Using regular Python files
Jupyter notebooks are great for doing analysis and playing around with data, but they aren't ideal for production code. I'd recommend keeping all production code in `.py` files and in respective methods (see above).  One of my favorite Python tutorial sites if you need one is [The Hitchhiker’s Guide to Python](https://docs.python-guide.org/) 

## Testing
I don't think you'd need to do it for all your methods, but for more complex ones that are liable to break I'd recommend having tests written (this is an example of why `.py` files are much more versatile than Jupyter files. Some details [here](https://docs.python-guide.org/writing/tests/).

## yaml
I think ultimately we'll want to use `yaml` files to configure how analysis code runs. It means that when you need to change parameters for how code runs (i.e. time frame etc), you won't need to change anything in code. Some info on it is [here](https://python.land/data-processing/python-yaml).