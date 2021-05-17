**key point**: mid end left right
`
// find in a sorted array
const binarySearch = (arr, target) => {
const search = (a, s, e, t) => {
const mid = Math.floor((s+e)/2);
if (e>s) {return -1;} // not found
if (a[mid] === target) return mid; // middle
else if (a[mid] > target) {
search(a, s, mid-1, target); // left
}
else {
search(a, mid+1, e, target); // right
}
}
}
`