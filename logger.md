"""Colored logging"""

import sys
import time
import logging
from functools import wraps
import pandas


from pyspark.sql import functions as F
from pyspark.sql import DataFrame
from pyspark.sql.types import BinaryType
from fcv_013_6hd_sm_fut_veronika._params import Storage


class CustomLogger(logging.Logger):
    """subclassing Logger class to enable logging spark dataframes

    Args:
        logging (Logger): subclassed logger
    """

    def __init__(self, name, level=logging.NOTSET):
        # Call the parent constructor to properly initialize the logger
        super().__init__(name, level)

    def debug(self, msg, *args, **kwargs):
        if not self.isEnabledFor(logging.DEBUG):
            return
        if "pyspark.sql.dataframe.DataFrame" in str(
            type(msg)
        ) or "pyspark.sql.connect.dataframe.DataFrame" in str(type(msg)):  # For Spark DataFrame
            msg.show(truncate=False, n=15)
            # print("\n".join([f"{field.name}: {field.dataType}" for field in msg.schema.fields]), "\n")
        else:
            if isinstance(msg, pandas.DataFrame):  # For Pandas DataFrame
                msg = msg.to_string(index=False)
            else:
                pass
            # Call the original info method with the modified message
            super().debug(msg, *args, **kwargs)

    # def info(self, msg, *args, **kwargs):
    #     if not self.isEnabledFor(logging.INFO):
    #         return
    #     if "pyspark.sql.dataframe.DataFrame" in str(
    #         type(msg)
    #     ) or "pyspark.sql.connect.dataframe.DataFrame" in str(type(msg)):  # For Spark DataFrame
    #         msg.show(truncate=False, n=15)
    #         # print("\n".join([f"{field.name}: {field.dataType}" for field in msg.schema.fields]), "\n")
    #     else:
    #         if isinstance(msg, pandas.DataFrame):  # For Pandas DataFrame
    #             msg = msg.to_string(index=False)
    #         else:
    #             pass
    #         # Call the original info method with the modified message
    #         super().info(msg, *args, **kwargs)

    # def warning(self, msg, *args, **kwargs):
    #     if not self.isEnabledFor(logging.WARNING):
    #         return
    #     if "pyspark.sql.dataframe.DataFrame" in str(
    #         type(msg)
    #     ) or "pyspark.sql.connect.dataframe.DataFrame" in str(type(msg)):  # For Spark DataFrame
    #         msg.show(truncate=False, n=15)
    #         # print("\n".join([f"{field.name}: {field.dataType}" for field in msg.schema.fields]), "\n")
    #     else:
    #         if isinstance(msg, pandas.DataFrame):  # For Pandas DataFrame
    #             msg = msg.to_string(index=False)
    #         else:
    #             pass
    #         # Call the original info method with the modified message
    #         super().warning(msg, *args, **kwargs)

    # def error(self, msg, *args, **kwargs):
    #     if not self.isEnabledFor(logging.ERROR):
    #         return
    #     if "pyspark.sql.dataframe.DataFrame" in str(
    #         type(msg)
    #     ) or "pyspark.sql.connect.dataframe.DataFrame" in str(type(msg)):  # For Spark DataFrame
    #         msg.show(truncate=False, n=15)
    #         # print("\n".join([f"{field.name}: {field.dataType}" for field in msg.schema.fields]), "\n")
    #     else:
    #         if isinstance(msg, pandas.DataFrame):  # For Pandas DataFrame
    #             msg = msg.to_string(index=False)
    #         else:
    #             pass
    #         # Call the original info method with the modified message
    #         super().error(msg, *args, **kwargs)

    # def critical(self, msg, *args, **kwargs):
    #     if not self.isEnabledFor(logging.CRITICAL):
    #         return
    #     if "pyspark.sql.dataframe.DataFrame" in str(
    #         type(msg)
    #     ) or "pyspark.sql.connect.dataframe.DataFrame" in str(type(msg)):  # For Spark DataFrame
    #         msg.show(truncate=False, n=15)
    #     else:
    #         if isinstance(msg, pandas.DataFrame):  # For Pandas DataFrame
    #             msg = msg.to_string(index=False)
    #             # print("\n".join([f"{field.name}: {field.dataType}" for field in msg.schema.fields]), "\n")
    #         else:
    #             pass
    #         # Call the original info method with the modified message
    #         super().critical(msg, *args, **kwargs)


class ColoredLogger(logging.Formatter):
    """adds colors to logging.formatter class

    Args:
        logging (string): log string format

    Returns:
        _type_: ColoredFormatter(logging.Formatter)
    """

    RESET = "\033[0m"
    WHITE = "\033[37m"  # White
    BLUE = "\033[34m"  # Blue
    YELLOW = "\033[33m"  # Yellow (used for warning)
    RED = "\033[31m"  # Red
    MAGENTA = "\033[35m"  # Magenta (used for critical)

    def format(self, record):
        """overriden logging.Formatter.format function
        additional format (colors) added after super formatting
        """
        # Define the color for the entire message based on the log level
        if record.levelno == logging.DEBUG:
            color = self.WHITE
        elif record.levelno == logging.INFO:
            color = self.BLUE
        elif record.levelno == logging.WARNING:
            color = self.YELLOW
        elif record.levelno == logging.ERROR:
            color = self.RED
        elif record.levelno == logging.CRITICAL:
            color = self.RED
        else:
            color = self.WHITE
        # Apply color to the entire log message
        formatted_message = f"{color}{super().format(record)}{self.RESET}"
        return formatted_message

    @classmethod
    def setup_logger(cls, module) -> logging.Logger:
        """set logger settings for collored formatting

        Returns:
            logging.Logger: configured logger
        """
        logging.setLoggerClass(CustomLogger)
        _logger = logging.getLogger(module)
        # Clear existing handlers
        for handler in _logger.handlers[:]:  # Create a copy to avoid modifying during iteration
            _logger.removeHandler(handler)
        # Create a new stream handler for stdout
        custom_handler = logging.StreamHandler(sys.stdout)
        custom_handler.setLevel(logging.DEBUG)  # Set level for the custom handler
        # Use the ColoredLogger
        formatter = ColoredLogger("%(asctime)s - %(name)s - %(levelname)s\n%(message)s\n")
        custom_handler.setFormatter(formatter)
        # Add the custom handler to the logger
        _logger.addHandler(custom_handler)
        # Disable propagation to avoid double logging
        _logger.propagate = False
        # set logging level
        _logger.setLevel(logging.DEBUG)  # Set the logger level
        return _logger


def loggerw(logger):
    """logs function name, params, execution time, results
        list and spark dataframe have special handling
        (checks are done using type(), as isinstance does not work in databricks connect for whatever reason)
    Args:
        logger (logging.logger): logger instance
    """

    def replace_binary_columns_with_empty(df: DataFrame) -> DataFrame:
        """
        Replace all BinaryType columns with empty (NULL) columns.
        If no binary columns are present, return the original DataFrame.
        """
        has_binary = any(isinstance(field.dataType, BinaryType) for field in df.schema.fields)

        if not has_binary:
            return df

        new_columns = []
        for field in df.schema.fields:
            if isinstance(field.dataType, BinaryType):
                new_columns.append(F.lit(None).cast(BinaryType()).alias(field.name))
            else:
                new_columns.append(F.col(field.name))

        return df.select(*new_columns)

    def info(args, kwargs, func):
        def args_to_str(args):
            """replace args"""
            new_args = []
            for arg in args:
                if type(arg) is str:
                    new_args.append(arg)
                elif type(arg) is bool or type(arg) is int:
                    new_args.append(str(arg))
                elif type(arg) is Storage:
                    new_args.append(f"(Storage T: {arg.table} L: {arg.location})")
                else:
                    temp = str(type(arg)).replace("class", "")[:60]
                    if "DataFrame" in temp:
                        temp = "dataframe"
                    new_args.append(temp)
            return "ARGS:   " + ", ".join(new_args)

        def kwargs_to_str(kwargs):
            """replace args"""
            new_kwargs = []
            for k, v in kwargs.items():
                if type(v) is str:
                    new_kwargs.append(f"{k} = {v}")
                elif type(v) is bool or type(v) is int:
                    new_kwargs.append(f"{k} = {str(v)}")
                elif type(v) is Storage:
                    new_kwargs.append(f"({k} = Storage T: {v.table} L: {v.location})")
                else:
                    temp = str(type(v)).replace('class', '')[:60]
                    if "DataFrame" in temp:
                        temp = "dataframe"
                    new_kwargs.append(f"{k} = {temp}")
            return "KWARGS: " + ", ".join(new_kwargs)

        return "\n".join([f"{func.__name__.upper()}", args_to_str(args), kwargs_to_str(kwargs)])

    def decorator(func):  # isinstance is not allowed in db connect
        @wraps(func)
        def wrapper(*args, **kwargs):
            argsinfo = info(args, kwargs, func)
            logger.info("%s", argsinfo)

            start_time = time.time()
            result = func(*args, **kwargs)

            if "list" in str(type(result)):
                execution_time = f"Executed in {time.time() - start_time:.0f} seconds"
                logger.debug("Count: %d, %s\n\n%s", len(result), execution_time, "\n".join(result[0:10]))
            elif "DataFrame" in str(type(result)):  # For Spark DataFrame
                df = replace_binary_columns_with_empty(result)
                # df = result
                logger.debug(df)
                execution_time = f"Executed in {time.time() - start_time:.0f} seconds"
                # logger.debug("rows %s, columns %s, %s\n", df.count(), len(df.columns), execution_time)
            else:
                execution_time = f"Executed in {time.time() - start_time:.0f} seconds"
                logger.debug("%s\n%s\n", execution_time, result)
            return result

        return wrapper

    return decorator
