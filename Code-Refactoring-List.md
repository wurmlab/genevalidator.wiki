* <strike>use Struct for Pair/Sequece/Hsp classes<br>
https://github.com/monicadragan/gene_prediction/blob/rubygem/lib/genevalidator/clusterization.rb<br>
-><br>
Pair = Struct.new(:x, :y) do<rb>
  # everything from def -(p) here<br>
end</strike><br>
* <strike> A: Would you agree to change: rspec -> minitest/spec and
shoulda/minitest? </strike> DONE
* <strike> https://github.com/monicadragan/gene_prediction/blob/rubygem/test/test_validation_open_reading_frame.rb~
<br>~ goes into .gitignore <br>
(https://github.com/yeban/sequenceserver/blob/master/.gitignore) </strike> DONE
* <strike> https://github.com/monicadragan/gene_prediction/blob/rubygem/lib/genevalidator/validation.rb#L43<br>
`begin` can be omitted.</strike> In fact not because there's a begin rescue block in there.
* <strike>https://github.com/monicadragan/gene_prediction/blob/rubygem/test/test_clusterization_2d.rb#L15<br>
-><br>
hash2 = Hash[vec2.group_by(&:x).map { |k, vs| [k, vs.length] }]</strike> In fact it was correct because I group by the whole structure (not only the x attribute)
* <strike>A: With regards to Validation, ValidationOutput and their corresponding
subclasses, my strategy would be something like:<br>
<br>
class FooBarValidation<br>
  Report = Struct.new(...)<br>
  def initialize; end<br>
  # validation_test method.  returns Report<br>
  def run; end<br>
end<br>
<br>
Behavior being:<br>
~ be able to run a validation given certain params (`run` method)<br>
~ return a Struct like object as their report<br>
<br>
Output:<br>
HTMLOutput.new(report)<br>
ConsoleOutput.new(report)<br>
GraphOutput.new(report)<br></strike>
* <strike>Y: write nicer code for html output with Twitter Bootstrap and write the html in code with Ruby ERB.</strike>
* <strike>CSS folder</strike>
* <strike>A: I would also `FooValidation.run(prediction, hits)` instead of
`FooValidation.run(hits, prediction)`.  The former reads as "validate
prediction against these hits".</strike>
* generate documentation with another template
* A: Rake tasks can be namespaced.  So this is also an option:<br>
rake test     -> rake test:unit<br>
rake output -> rake test:tool<br>
