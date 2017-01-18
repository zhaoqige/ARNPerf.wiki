````
sub print_version {
  my ($_v) = @_;
  printf " Version: %s\n", $_v;
}


&print_version("Field6CLI");
```
```
my %gps = ( lat => 40, lng => 120 );
my %gps_last = ( lat => 39, lng => 119 );

&gps_fence_calc(\%gps, \%gps_last);

# pass in 2 hash struct
# need to pass in reference/address
sub gps_fence_calc {
  my ($_gps, $_gps_last) = @_;
  printf "current: %.8f, %.8f\n", $$_gps{lat}, $$_gps{lng};
}
```