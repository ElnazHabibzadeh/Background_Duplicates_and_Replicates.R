r
# ================================================
# Background: Duplicates and Replicates
# پیش‌زمینه: موارد تکراری و تکرارها

# ================================================

# ---------- Section 1: ایجاد تکرارها ----------
control$replicates <- 3
xtmp <- NULL
for (i in 1:nrow(xnew)) {
  if (!any(apply(x, 1, identical, xnew[i, ]))) {
    xtmp <- rbind(xtmp, xnew[rep(i, control$replicates - 1), ])
  }
}
xnew <- rbind(xnew, xtmp)
xnew
## [,1] [,2]
## [1,] -0.01292055 -0.02666901
## [2,] -0.01292055 -0.02666901
## [3,] -0.01292055 -0.02666901

# ---------- Section 2: جایگزینی نقاط تکراری ----------
for (i in 1:nrow(xnew)) {
  if (any(apply(x, 1, identical, xnew[i, ]))) {
    warning("Duplicate is replaced by random solution.")
    control$designControl$replicates <- 1
    control$designControl$size <- 1
    xnew[i, ] <- designUniformRandom(lower, upper, control$designControl)
  }
}
xnew
## [,1] [,2]
## [1,] -0.01292055 -0.02666901
## [2,] -0.01292055 -0.02666901
## [3,] -0.01292055 -0.02666901

# ---------- Section 3: جایگزینی دو نقطه شناخته شده ----------
xnew <- x[1:2, ]
for (i in 1:nrow(xnew)) {
  if (any(apply(x, 1, identical, xnew[i, ]))) {
    warning("Duplicate is replaced by random solution.")
    control$designControl$replicates <- 1
    control$designControl$size <- 1
    xnew[i, ] <- designUniformRandom(lower, upper, control$designControl)
  }
}
xnew
## [,1] [,2]
## [1,] 0.6704420 0.1762307
## [2,] 0.5094811 0.3023359
