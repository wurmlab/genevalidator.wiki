* use Struct for Pair/Sequece/Hsp classes
https://github.com/monicadragan/gene_prediction/blob/rubygem/lib/genevalidator/clusterization.rb
->
Pair = Struct.new(:x, :y) do
  # everything from def -(p) here
end
*