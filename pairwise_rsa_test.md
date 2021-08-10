Performs all pairwise (two-alternative forced choice)
comparisons between two similarity structures larger than 4x4.
  
ACC = PAIRWISE_RSA_TEST( M1, M2 ) returns the results (binary) of each
  pairwise comparison in a vector.
 
  M1 and M2 must be square, symmetric, and the same size, but they may be
  populated with any distance values (Pearson R, Fisher R-to-Z, euclidean
  distance, etc).
 
  For n-by-n similarity matrices, all pairs of rows (all n-pick-2) are
  tested using: combnk(1:n,2). List of comparisons (COMP) also available:
  [ ACC, COMP ] = PAIRWISE_RSA_TEST( M1, M2 )


Example:

`[accuracy, comparisons] = pairwise_rsa_test(test_matrix,training_matrix);`