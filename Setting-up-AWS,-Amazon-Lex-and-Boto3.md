## Setting up AWS

In order to proceed onto this section of the setup, you will need to have a AWS account and have generated a AWS Access Key ID and AWS Secret Access Key.

To configure AWS, enter the following command onto a terminal:

`aws configure`

You will be then presented with the following prompts:

`AWS Access Key ID [None]:  `  
`AWS Secret Access Key [None]:  `  
`Default region name [None]: us-west-2  `  
`Default output format [None]:  `  

Type the corresponding strings that correspond to your AWS account.

## Amazon's Lex

Our chatbot also uses Amazon's Lex to help separate particular questions that can are modular such asking for staff emails, phone numbers and office numbers. 

The creation of intents is what drives this particular feature...

This part of the tutorial is still under construction!

## Code Changes

If you somehow manage to create intents and successfully build and publish a Lex Chatbot, you must change the lines 41 and 42 of **`app.py`** to correspond with the Chatbot you configured on AWS.

        lex_response = runtime_client.post_text(
                            botName='CHANGE_ME',
                            botAlias='CHANGE_ME',
                            userId='01',
                            inputText=str(input_dictionary["input"])
                        )