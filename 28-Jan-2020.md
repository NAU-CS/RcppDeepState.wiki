brainstorm what an Rcpp test harness might look like:
```cpp

TEST(integer_Set, Ranges) {
   int data_size = DeepState_IntInRange(0,INT_MAX);
   int max_seg_size = DeepState_IntInRange(0,INT_MAX);
   Rcpp::NumericVector data_vec(data_size);
   Rcpp::IntegerVector max_segments(max_seg_size);
   for(int i=0; i<data_size; i++){
     OneOf(
	   [&] {data_vec[i] = DeepState_Double();},
	   [&] {data_vec[i] = RcppMissing();});
   }
   for(int i=0; i<max_seg_size; i++){
     max_segments[i] = DeepState_Int();
   }
   rcpp_result_gen = Rcpp::wrap(rcpp_binseg_normal(data_vec, max_segments));
}
```

commands for running AFL and libfuzzer (after having compiled the test harness):
```shell
deepstate-afl -i input_files -o afl_output ./testcblosc2_AFL
./testcblosc2_LF libfuzzer_output
```
