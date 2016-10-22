I forked this project. I did not want to put in a pull request since I was unsure if the changes I made had the highest level of compatibility. It is working for me now (totally awesome!). 

I stumbled across this project because I was disgusted with Microsoft's supports for merging PSTs. They want you to buy a 3rd party tool for this! Really!! That is so lame it makes me angry.

I had about 20-30 PST that I wanted to consolidate. The forked version allows you to specify a search directory and a new PST file to merge into.

My tweaking with the existing code involved hitting the following issues:

A few different issues:
1) The unique key that was being generated was throwing an exception on a couple of different terms related to attachment identifier and destination. The remaining key parts appear to still be unique enough.

2) Needed to merge N files instead of just two.

3) The store retrieval was failing on _outlookNameSpace.Stores[PSTName] so I changed the search to be based on the FilePath property containing the to be merged PST file name. The original
PST1 or PST2 PSTName lookups did not make sense to me. This could potential be a regression between outlook version. Not totally sure. These changes were made working with:
Microsoft Office Professional Plus 2010.
